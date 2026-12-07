# EXP-02A Tweaks — Builder Prompt

## Your Mission

You are applying 6 refinements to the live Code Chords experiment (Section A). The experiment is already working — you're improving it, not rebuilding it. The physics, audio engine, and chord progression are all functional. You're adding a metronome, redesigning the interaction model, exposing audio controls, fixing responsive sizing, and improving the mobile settings experience.

## Required Reading (Do This First)

1. **Read `Specs/EXP02_TWEAKS_A.md`** — the full spec. Six tasks (T.1–T.6) with implementation details, acceptance criteria, and build order. Single source of truth.

2. **Read `components/experiments/CollisionChanges/CollisionChanges.tsx`** — main component. You're removing click-to-spawn, adding chord dropdown, adding audio control watchers, and fixing orb sizing.

3. **Read `components/experiments/CollisionChanges/audioEngine.ts`** — audio engine. You're adding: metronome (Tone.Transport + loop), decay setter, reverb setter.

4. **Read `components/experiments/CollisionChanges/useChordProgression.ts`** — chord timer. You're adding `jumpToChord()` and refactoring the timer to sync with Tone.Transport BPM.

5. **Read `components/experiments/CollisionChanges/useParticlePhysics.ts`** — physics hook. You're changing `setOrbSizes()` from binary (mobile/desktop) to continuous (viewport width).

6. **Read `components/ExperimentFrame.tsx`** and **`ExperimentFrame.module.css`** — shared frame. You're adding: mobile viewport push on settings open, new control renderers (tempo, time signature, decay, reverb).

7. **Read `lib/ExperimentControlsContext.tsx`** — context. You're adding `tempo`, `timeSignature`, `decay`, `reverbMix` to the interface.

8. **Read `data/experiments.ts`** — experiment config. You're fixing the letter from '1' to 'A', updating hints/instructions, and adding new controls.

## Build Order

**Do these in order:**

### 1. T.6 — Fix Section Label (2 min)
In `data/experiments.ts`, change `letter: '1'` to `letter: 'A'` in `codeChordsSectionConfigs[0]`.

### 2. T.5 — Viewport-Responsive Orbs (15 min)
In `useParticlePhysics.ts`, replace the binary `setOrbSizes(mobile: boolean)` with `setOrbSizes(viewportWidth: number)` that scales linearly. In `CollisionChanges.tsx`, call it with `window.innerWidth` instead of the boolean.

### 3. T.1 — Mobile Settings Push (20 min)
In `ExperimentFrame.module.css`, add a mobile-only transform on `.viewportWrap` when settings are open. In `ExperimentFrame.tsx`, conditionally apply the class. Test with BOTH experiments.

### 4. T.4 — Decay & Reverb Controls (30 min)
Add `setDecay()` and `setReverbMix()` to `audioEngine.ts`. Add `decay` and `reverbMix` to the controls context. Add control renderers in ExperimentFrame. Wire them in CollisionChanges.

### 5. T.2 — Chord Selection Dropdown (45 min)
Remove click/tap spawn handlers. Add HTML dropdown overlay in bottom-left of canvas. Add `jumpToChord()` to progression API. Move chord indicator from top-right to centered, low-opacity symbol. Update hints and instructions in experiments.ts.

### 6. T.3 — Jazz Metronome (60 min)
Add metronome to audioEngine (Tone.Transport, swing, brush synth). Refactor chord timing to derive from BPM × time signature. Add tempo and time signature controls. This is the biggest change — take your time.

## Key Design Decisions

### Metronome sound
Try a **jazz brush** first: `Tone.NoiseSynth` with very short envelope (attack 0.001, decay 0.06–0.08), a bandpass filter around 3–5kHz, volume at -20dB. It should sound like a drummer's brush on a snare. Accent beat 1 slightly (2dB louder, slightly longer decay). If the brush sounds too harsh, try a softer membrane hit (Tone.MembraneSynth at 600–800Hz, very short decay).

### Chord dropdown styling
Match the experiment's visual language: transparent background, thin 1px border at 12% opacity of `--dun`, DM Sans 11px, text at 30% opacity. Native `<select>` is fine on mobile (it opens the system picker). On desktop, you can keep the native select or build a minimal custom dropdown — native is preferred for simplicity.

### Metronome + chord sync
The key insight: once the metronome is running on `Tone.Transport`, chord changes should be scheduled relative to the Transport timeline, not with `setTimeout`. Use `Tone.Transport.scheduleRepeat()` for chord changes, with the interval derived from:
```
chordInterval = (timeSignature * 60 / bpm) * barsPerChord  // in seconds
```
Where `barsPerChord = 2`.

## What You're Adding to ExperimentControlsContext

```typescript
export interface ExperimentControls {
  speed: number;          // existing — keep for EXP-01
  easing: EasingType;     // existing — keep for EXP-01
  shuffleKey: number;     // existing
  activeSection: number;  // existing
  replayKey: number;      // existing
  tempo: number;          // NEW — BPM (80, 120, 160)
  timeSignature: 3 | 4;   // NEW — jazz waltz or swing
  decay: number;          // NEW — envelope decay seconds
  reverbMix: number;      // NEW — reverb wet 0–1
}
```

Add sensible defaults: `tempo: 120`, `timeSignature: 3`, `decay: 1.5`, `reverbMix: 0.3`.

## New Controls in ExperimentFrame

You need to add 4 new control renderers alongside the existing `speed`, `easing`, and `shuffle`:

**Tempo** (`hasControl('tempo')`):
- Three buttons: `80` (Ballad), `120` (Medium), `160` (Up)
- Same `ctrlBtn` / `ctrlBtnActive` styling as existing Speed control

**Time Signature** (`hasControl('timeSignature')`):
- Two buttons: `3/4` and `4/4`

**Decay** (`hasControl('decay')`):
- Three buttons: `Short` (0.3), `Medium` (1.5), `Long` (3.0)

**Reverb** (`hasControl('reverb')`):
- Three buttons: `Dry` (0.0), `Medium` (0.3), `Wet` (0.6)

## ⚠️ What You Must NOT Break

1. **Section A physics** — free-float collisions, cursor gravity, gyro tilt. Identical behavior.
2. **Audio engine `playDyad()`** — collision sounds are unchanged. New functions are additive.
3. **Voice-leading** — the greedy closest-frequency assignment is untouched.
4. **EXP-01 (Generative Typography)** — completely untouched. The mobile push (T.1) should help it, not break it.
5. **ExperimentFrame** — the new controls are gated behind `hasControl()`. EXP-01 sections that don't list these controls won't see them.
6. **Chord progression continuity** — the ii-V-I-IV cycle keeps running. `jumpToChord()` just repositions it.

## Acceptance Criteria (All 6 Tasks)

1. Bottom bar tile shows "A" not "1"
2. Orb sizes scale with viewport width — bigger screens get bigger orbs
3. On mobile, settings panel pushes experiment canvas upward smoothly
4. Decay control audibly changes note length (Short = staccato, Long = sustained)
5. Reverb control audibly changes spaciousness (Dry = tight, Wet = lush)
6. Click/tap no longer spawns orbs
7. Chord dropdown appears in bottom-left corner, styled minimally
8. Selecting a chord immediately retunes all orbs
9. Centered chord symbol displays at ~8% opacity, flashes on change
10. Metronome plays with jazz swing feel after audio init
11. Metronome has a soft brush sound, not harsh click
12. Tempo control works (80/120/160 BPM)
13. Time signature toggle works (3/4 and 4/4)
14. Chord changes sync to metronome beat (every 2 bars)
15. EXP-01 is unaffected
16. 60fps across all changes
17. `npm run build` — zero errors

## When You're Done

Add your builder notes to `Specs/EXP02_TWEAKS_A.md`. Document: metronome sound choice, BPM-to-chord sync approach, orb size tuning values, and any deviations from spec.
