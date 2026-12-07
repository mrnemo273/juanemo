# EXP-02B Piano Split — Builder Prompt

## Your Mission

Add a new Section B ("Piano Split") to the Code Chords experiment. This section splits the canvas into two halves — bass clef and treble clef — mimicking a jazz pianist's two hands. Both halves share the same chord progression and metronome but run independent physics. Bass collisions pan left, treble pans right. The result is a stereo jazz piano played by particle physics.

**This section slots in after Section A.** The existing B–F sections (Gravity Well, Flock, Magnets, Freeze & Release, Rain) shift to C–G. You need to update the section letters in the data.

---

## Required Reading (Do This First)

| Priority | File | Why |
|----------|------|-----|
| 1 | `Specs/EXP02_PIANO_SPLIT.md` | Full spec — layout, voicing split, physics, audio, stereo panning, acceptance criteria |
| 2 | `components/experiments/CollisionChanges/CollisionChanges.tsx` | Main component — you're adding section B rendering + dual physics |
| 3 | `components/experiments/CollisionChanges/audioEngine.ts` | Audio engine — you're adding stereo panning + dual synths |
| 4 | `components/experiments/CollisionChanges/useParticlePhysics.ts` | Physics hook — understand the API, you'll create dual instances or extend for split mode |
| 5 | `components/experiments/CollisionChanges/chordData.ts` | Chord data — you need to split voicings into bass/treble assignments |
| 6 | `data/experiments.ts` | Section configs — insert Piano Split as index 1, shift existing sections |
| 7 | `Specs/EXP02_TWEAKS_A.md` | Section A tweaks — understand the metronome, controls, chord dropdown you're inheriting |

---

## ⚠️ Critical: What the Builder Changed in Section A

The Section A tweaks builder made significant deviations from the original spec. **You MUST build on the actual code, not the original spec.** Key realities:

1. **Chords are USER-DRIVEN ONLY.** There is no auto-advancing progression. `progression.start()` is never called. Users pick chords from a custom dropdown via `jumpToChord(idx)`. The metronome is purely rhythmic — it doesn't trigger chord changes.

2. **Audio starts on first chord pick**, not on tap-anywhere. The overlay is gone. `handleChordPick()` calls `handleAudioStart()` which initializes Tone.js + starts the metronome.

3. **`playChordStrum(freqs)`** plays an arpeggiated strum (70ms stagger, low-to-high) when a chord is selected. Piano Split must split this stereo.

4. **Edge bounce audio** — orbs play `playNote(freq, velocity)` when hitting walls. Physics exposes `edgeBouncesRef` with `{ frequency, velocity }[]`. Piano Split must route these through the correct panner.

5. **`paused: boolean`** on ExperimentControls — RAF loop skips stepping when settings panel is open.

6. **Spawn spring animation** — 250ms damped spring scale on orb spawn and retune.

7. **ExperimentFrame is `position: fixed`**, not CSS Grid. Doesn't affect the experiment component directly.

8. **Custom dropdown** — not native `<select>`. Bone/cream overlay with `.chordDropdown/.chordToggle/.chordMenu/.chordOption` CSS classes.

9. **Centered chord label** — Georgia italic 72px (48px mobile), 6% opacity, flash to 16% on change. Shows full chord name, not symbol.

10. **Orb sizing** — scales to 3840px viewport (not 2560px). Range: min 20–100px, max 40–250px.

---

## Architecture Overview

### Two physics worlds, one canvas

The key architectural choice: **two separate particle arrays** — `bassParticles` and `trebleParticles`. Each runs its own physics step within its own bounded rectangle. They never interact physically.

**Don't try to use a single particle array with side tags.** Two arrays is cleaner for: independent collision detection, per-side sound routing, and per-side cursor gravity.

### Shared systems

These are shared (not duplicated):
- `Tone.Transport` (metronome) — one instance, center-panned
- Chord progression — one `useChordProgression()` instance
- Canvas rendering context — one `<canvas>`, draw both halves
- Controls — same tempo, time signature, decay, reverb controls
- Chord dropdown — one dropdown, retunes both halves

### Per-side systems

These are independent per half:
- Particle array + physics step
- `Tone.PolySynth` (different config for bass vs treble)
- `Tone.Panner` (bass = -0.7, treble = +0.7)
- Cursor/touch gravity well detection
- Collision event handling + sound triggering
- Orb initialization (different frequencies, different sizes)

---

## Voicing Assignment

When a chord changes, split its notes between the two halves:

```typescript
// Given a chord like Dm7: D4(293), F4(349), A4(440), C5(523), ninth E5(659)

// Bass clef (left hand): root, 5th, low-octave root
const bassFreqs = [
  chord.frequencies[0],       // root  (D4 = 293)
  chord.frequencies[2],       // 5th   (A4 = 440)
  chord.frequencies[0] / 2,   // root-8vb (D3 = 146)
];
const bassNotes = [chord.notes[0], chord.notes[2], chord.notes[0]];

// Treble clef (right hand): 3rd, 7th, 9th, high-octave 5th
const trebleFreqs = [
  chord.frequencies[1],       // 3rd   (F4 = 349)
  chord.frequencies[3],       // 7th   (C5 = 523)
  chord.ninth!.frequency,     // 9th   (E5 = 659)
  chord.frequencies[2] * 2,   // 5th-8va (A5 = 880)
];
const trebleNotes = [chord.notes[1], chord.notes[3], chord.ninth!.note, chord.notes[2]];
```

### Voice-leading on chord change

Run voice-leading independently for each half. Bass particles (3) retune to the new bass voicing. Treble particles (4) retune to the new treble voicing. Use the same greedy closest-frequency assignment from `voiceLeadAssignment()`, but called twice — once per side.

---

## Audio Setup

### Two PolySynths

```typescript
// Bass synth — warmer, rounder
const bassSynth = new Tone.PolySynth(Tone.FMSynth, {
  harmonicity: 2,           // lower = warmer
  modulationIndex: 0.6,
  oscillator: { type: 'sine' },
  envelope: {
    attack: 0.005,          // slightly softer attack
    decay: 2.0,             // longer sustain
    sustain: 0.05,
    release: 2.5,
  },
  volume: -10,              // bass needs presence
});

// Treble synth — brighter, matches Section A
const trebleSynth = new Tone.PolySynth(Tone.FMSynth, {
  harmonicity: 4,
  modulationIndex: 0.8,
  oscillator: { type: 'sine' },
  envelope: {
    attack: 0.001,
    decay: 1.5,
    sustain: 0.0,
    release: 2.0,
  },
  volume: -14,
});
```

### Stereo panning

```typescript
const bassPanner = new Tone.Panner(-0.7);
const treblePanner = new Tone.Panner(0.7);

// Route: bassSynth → bassPanner → delay → reverb → destination
// Route: trebleSynth → treblePanner → delay → reverb → destination
bassSynth.chain(bassPanner, delay, reverb, Tone.getDestination());
trebleSynth.chain(treblePanner, delay, reverb, Tone.getDestination());
```

### Playing collisions

When a collision happens on the bass side, use `bassSynth`. When on the treble side, use `trebleSynth`. The dyad is still two notes from the collision pair — the only difference is which synth plays them and which panner routes them.

Extend `audioEngine.ts`:
```typescript
export function playBassDyad(freq1: number, freq2: number, velocity: number): void { ... }
export function playTrebleDyad(freq1: number, freq2: number, velocity: number): void { ... }
```

Or generalize with a `side` parameter:
```typescript
export function playDyadStereo(freq1: number, freq2: number, velocity: number, side: 'bass' | 'treble'): void { ... }
```

### Edge bounce audio (per-side)

Section A already has `playNote(freq, velocity)` for wall bounces. Add a stereo version:
```typescript
export function playNoteStereo(freq: number, velocity: number, side: 'bass' | 'treble'): void {
  const synth = side === 'bass' ? bassSynth : trebleSynth;
  if (!synth || !initialized) return;
  const vel = Math.max(0.05, Math.min(0.6, velocity * 0.4));
  synth.triggerAttackRelease(Tone.Frequency(freq).toNote(), '16n', Tone.now(), vel);
}
```

### Stereo chord strum

Section A plays `playChordStrum(allFreqs)`. Piano Split splits it:
```typescript
export function playChordStrumStereo(
  bassFreqs: number[],
  trebleFreqs: number[],
  velocity = 0.35
): void {
  if (!initialized) return;
  const now = Tone.now();
  const stagger = 0.07;
  // Bass strum through left panner
  const sortedBass = [...bassFreqs].sort((a, b) => a - b);
  for (let i = 0; i < sortedBass.length; i++) {
    bassSynth!.triggerAttackRelease(
      Tone.Frequency(sortedBass[i]).toNote(), '4n', now + i * stagger, velocity
    );
  }
  // Treble strum through right panner, offset to follow bass
  const trebleOffset = sortedBass.length * stagger;
  const sortedTreble = [...trebleFreqs].sort((a, b) => a - b);
  for (let i = 0; i < sortedTreble.length; i++) {
    trebleSynth!.triggerAttackRelease(
      Tone.Frequency(sortedTreble[i]).toNote(), '4n', now + trebleOffset + i * stagger, velocity
    );
  }
}
```

### Decay & reverb controls

Section A uses `setDecay(value)` and `setReverbMix(value)` which modify the single synth/reverb. Piano Split needs these to affect BOTH synths:
```typescript
export function setDecayStereo(value: number): void {
  bassSynth?.set({ envelope: { decay: value } });
  trebleSynth?.set({ envelope: { decay: value } });
}
```
The reverb is shared (both synths chain through it), so `setReverbMix` works as-is.

---

## Canvas Layout Detection

### Which half is the cursor in?

```typescript
function getCursorSide(
  cx: number, cy: number,
  w: number, h: number,
  isMobile: boolean
): 'bass' | 'treble' {
  if (isMobile) {
    return cy < h / 2 ? 'treble' : 'bass';
  }
  return cx < w / 2 ? 'bass' : 'treble';
}
```

### Bounds per half

```typescript
function getHalfBounds(side: 'bass' | 'treble', w: number, h: number, isMobile: boolean) {
  if (isMobile) {
    return side === 'treble'
      ? { x: 0, y: 0, w, h: h / 2 }
      : { x: 0, y: h / 2, w, h: h / 2 };
  }
  return side === 'bass'
    ? { x: 0, y: 0, w: w / 2, h }
    : { x: w / 2, y: 0, w: w / 2, h };
}
```

---

## Orb Sizing

Use 65% of Section A's sizes. Bass orbs get an additional 15% bump (feels heavier):

```typescript
const SPLIT_SCALE = 0.65;
const BASS_BOOST = 1.15;

// After calling setOrbSizes(viewportWidth):
const trebleMin = Math.round(ORB_RADIUS_MIN * SPLIT_SCALE);
const trebleMax = Math.round(ORB_RADIUS_MAX * SPLIT_SCALE);
const bassMin = Math.round(trebleMin * BASS_BOOST);
const bassMax = Math.round(trebleMax * BASS_BOOST);
```

---

## Rendering

### Draw order

1. Clear canvas, fill with `--gunmetal` background
2. Draw bass collision lines (within bass bounds)
3. Draw treble collision lines (within treble bounds)
4. Draw bass orbs
5. Draw treble orbs
6. Draw divider line (on top of everything)
7. Draw chord labels (one per half)
8. Draw optional "L.H." / "R.H." labels (fade out after 3s)

### Chord labels (per-half)

**Bass half center:** Show root + quality (e.g., "Dm") — the foundation.
**Treble half center:** Show extension (e.g., "7") — the color.

Use Georgia italic (matching Section A's builder output), 6% opacity, flash to 16% on chord change over 500ms. Sizes: ~54px desktop, ~36px mobile (slightly smaller than Section A since each half is smaller).

### Spawn spring animation

Include the same damped spring scale from Section A:
```typescript
const spawnAge = time - p.spawnTime;
let spawnScale = 1;
if (spawnAge < 250) {
  const t = spawnAge / 250;
  spawnScale = 1 - 0.7 * Math.exp(-6 * t) * Math.cos(t * Math.PI * 2.5);
}
```
This plays on initial orb creation AND on chord retune (because `retuneParticles` resets `spawnTime`).

### Pause support

Check `controlsRef.current.paused` at the top of the RAF loop. When true, skip physics stepping and just re-render the static frame. Same pattern as Section A.

---

## Section Switching

### When switching TO Piano Split (Section B)

1. Fade-out transition plays (ExperimentFrame handles this)
2. Initialize two particle arrays with the current chord's bass/treble voicing
3. Start rendering the split layout
4. Chord progression keeps running — don't reset it

### When switching AWAY from Piano Split

1. Fade-out transition plays
2. Dispose the dual synths + panners (or keep them pooled if perf is fine)
3. Next section initializes its own particles

---

## Data Model Updates

### `data/experiments.ts`

1. Insert `pianoSplitSectionConfig` at index 1 in `codeChordsSectionConfigs`
2. Insert `'Piano Split'` at index 1 in the `sections` array
3. Update existing section configs for C–G (change letter fields):
   - Gravity Well: B → C
   - Flock: C → D
   - Magnets: D → E
   - Freeze & Release: E → F
   - Rain: F → G

**Note:** Sections C–G don't exist in code yet (only spec'd). If their section configs aren't in `data/experiments.ts` yet, you only need to update the spec references — no code changes for those letters.

### PhysicsMode type

Add `'pianoSplit'` to the union:
```typescript
type PhysicsMode = 'freeFloat' | 'pianoSplit' | 'orbit' | 'flock' | 'magnets' | 'freezeRelease' | 'rain';
```

---

## ⚠️ What You Must NOT Break

1. **Section A (Collision Changes)** — must work identically. Piano Split is additive.
2. **Metronome** — shared. Do NOT create a second `Tone.Transport`.
3. **Chord progression** — shared. Both halves read from the same instance.
4. **Audio engine core** — `playDyad()` still works for Section A. New stereo functions are additive.
5. **ExperimentFrame** — no structural changes. Only data changes (new section in array).
6. **Controls** — Piano Split uses the SAME controls as Section A (tempo, time signature, decay, reverb).
7. **Build** — `npm run build` must pass with zero errors.

---

## Acceptance Criteria

1. Canvas splits visually — side-by-side on desktop, stacked on mobile
2. Divider line is 1px, --dun at 8% opacity
3. Bass half: 3 orbs (root, 5th, low root). Treble half: 4 orbs (3rd, 7th, 9th, high 5th)
4. Orbs NEVER cross the divider
5. Bass collisions pan left (-0.7), treble collisions pan right (+0.7) — audible stereo
6. Bass synth sounds warmer (lower harmonicity), treble sounds brighter
7. Both halves retune simultaneously when user picks a chord from dropdown (NO auto-advance)
8. Voice-leading works correctly within each half
9. Cursor gravity only affects the half it's in
10. Gyro tilt affects both halves
11. Metronome plays center (mono), shared
12. All controls work (tempo, time signature, decay, reverb)
13. Chord dropdown retunes both halves + stereo strum (bass left, treble right)
14. "B" tile appears in pagination bar, between A and C
15. Mobile: treble on top, bass on bottom
16. Orbs are ~65% of Section A's sizes, bass slightly larger than treble
17. Edge bounces play notes through the correct stereo panner per side
18. Physics pauses when settings panel is open (`paused: true`)
19. Spawn spring animation plays on orb init and chord retune (matching Section A)
20. Chord labels use Georgia italic, split between halves (root+quality left, extension right)
21. Audio starts on first chord pick from dropdown (same flow as Section A)
22. `npm run build` — zero errors

---

## When You're Done

Add builder notes to `Specs/EXP02_PIANO_SPLIT.md`. Document: stereo panning values, synth configs, orb size tuning, any deviations from spec.
