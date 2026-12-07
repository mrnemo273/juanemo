# EXP-02 Sections C–G (formerly B–F) — Code Chords Variations

> **⚠️ LETTER SHIFT (2026-03-20):** Section B is now "Piano Split" (see `Specs/EXP02_PIANO_SPLIT.md`).
> All sections in this spec shift by one letter:
> - B Gravity Well → **C**
> - C Flock → **D**
> - D Magnets → **E**
> - E Freeze & Release → **F**
> - F Rain → **G**
>
> The PhysicsMode type, sectionConfigs, and section letter references throughout this spec need updating when built. The physics math, audio behavior, and interaction design are all unchanged.

## Sprint Goal

Expand Experiment 02 (Code Chords) from a two-section experiment (A: free-float, B: piano split) to an eight-section exploration. Each new section uses the same Tone.js audio engine, chord progression, and per-note color palette but applies a different physics model to the orbs. Sections C–G each reveal a different facet of jazz harmony through interaction: orbital motion, flocking, consonance/dissonance magnets, freeze/release dynamics, and rain-like particle emission.

## Status: `IN PROGRESS` 🔵

## Depends On: EXP-02 Section A (complete ✅), EXP-02A Tweaks (complete ✅), EXP-02B Piano Split

---

## Prerequisites

Read these files before writing any code:

| File | Why |
|------|-----|
| `components/experiments/CollisionChanges/CollisionChanges.tsx` | Main component — you're adding section switching here |
| `components/experiments/CollisionChanges/useParticlePhysics.ts` | Physics hook — you're extending it with mode-based behavior |
| `components/experiments/CollisionChanges/useChordProgression.ts` | Chord timer — unchanged, but understand the `onChordChange` API |
| `components/experiments/CollisionChanges/audioEngine.ts` | Audio — unchanged, just call `playDyad()` from new sections |
| `components/experiments/CollisionChanges/chordData.ts` | Chord data — unchanged, but Magnets section needs interval math (add here) |
| `components/experiments/CollisionChanges/types.ts` | Particle interface — needs new optional fields for orbit/flock/magnet modes |
| `data/experiments.ts` | Experiment entry — update `sections` array and `sectionConfigs` |
| `components/ExperimentFrame.tsx` | Frame — understand how it renders pagination tiles and passes `activeSection` |
| `Specs/EXP02_COLLISION_CHANGES.md` | Original spec + builder notes — physics tuning values, audio config, known issues |
| `lib/useDeviceOrientation.ts` | Gyro hook — imported by CollisionChanges, used across all sections |

---

## Architecture: Section Switching

### How ExperimentFrame handles sections

ExperimentFrame reads `sections` from the experiment data. When `sections.length > 1`:
- Pagination tiles (A, B, C...) render in the bottom bar
- Clicking a tile sets `activeSection` in `ExperimentControlsContext`
- A 3-phase transition plays: 100ms fade-out → 350ms spinning arrow → 100ms fade-in
- The experiment component reads `activeSection` and renders accordingly

### How CollisionChanges should switch sections

Currently CollisionChanges ignores `activeSection` (single section). The refactor:

1. Read `activeSection` from `ExperimentControlsContext`
2. On section change: reset particles, reinitialize with the new section's physics mode
3. Each section uses the SAME canvas, SAME audio engine, SAME chord progression
4. Only the physics `step()` behavior and interaction model change per section
5. The chord progression timer does NOT reset on section switch — it keeps ticking across sections

### Physics Mode

Extend `useParticlePhysics` with a `mode` parameter:

```ts
type PhysicsMode = 'freeFloat' | 'orbit' | 'flock' | 'magnets' | 'freezeRelease' | 'rain';
```

The `step()` function branches on mode to apply different position-update and force logic. Collision detection and sound triggering remain identical across all modes.

---

## Section B — Gravity Well

### Physics: Orbital Motion

Each particle orbits a central point (screen center by default). Replace linear drift with circular motion:

```ts
// Per particle, each frame:
particle.angle += particle.angularVelocity * dt;
particle.x = centerX + particle.orbitRadius * Math.cos(particle.angle);
particle.y = centerY + particle.orbitRadius * Math.sin(particle.angle);
```

**Kepler's law (simplified):** `angularVelocity = K / Math.sqrt(orbitRadius³)` where K is a tuning constant. Inner orbits are faster.

**Orbit assignment:**
- Chord tones (root, 3rd, 5th, 7th) → inner orbits (60–100px from center)
- Extensions (9th, octave doublings) → outer orbits (120–180px)
- Assign radii so that different orbit speeds create periodic collision opportunities

**Slingshot interaction:**
- Desktop: click-drag an orb → on release, the drag vector becomes a velocity that transitions the orb to a new orbit radius (higher velocity = wider orbit)
- Mobile: tap an orb + tilt to fling (or simpler: tap to cycle an orb between inner and outer orbit)

**Tilt = offset center:**
- On mobile, gyro tilt shifts the orbit center point off-screen-center. This warps circular orbits into visually elliptical paths (the orbs still orbit the shifted center, but relative to the viewport they trace ellipses). `gammaNorm` → center X offset (±80px), `betaNorm` → center Y offset (±60px).

**Collisions:**
- Same circle-circle detection as Section A
- Same `playDyad()` call
- Same cooldown (600ms per pair)
- Collision response: after sounding, both orbs get a small radial velocity kick (±5px/s) that decays back to their stable orbit over ~1s

### New Particle Properties

```ts
// Add to Particle interface (optional, only used in orbit mode)
orbitRadius?: number;
angularVelocity?: number;
angle?: number;
targetOrbitRadius?: number;  // For slingshot transitions
```

### Visuals

- Same orb rendering as Section A (flat fill + vibrant stroke + note label)
- Add faint orbit ring guides: thin circles at each orbit radius (DUN at 3% opacity)
- Central mass: subtle radial glow (DUN, 5% opacity, 60px radius)
- On collision: same brightness pulse + collision line

---

## Section C — Flock

### Physics: Boids Algorithm

Replace individual drift with three flocking rules applied per-frame to each particle:

1. **Separation:** Steer away from neighbors closer than `separationRadius` (30px). Force inversely proportional to distance.
2. **Alignment:** Steer toward the average velocity direction of neighbors within `alignmentRadius` (80px).
3. **Cohesion:** Steer toward the average position of neighbors within `cohesionRadius` (120px).

```ts
// Per particle, each frame:
const separation = calculateSeparation(particle, neighbors, 30);
const alignment = calculateAlignment(particle, neighbors, 80);
const cohesion = calculateCohesion(particle, neighbors, 120);

particle.vx += separation.x * 1.5 + alignment.x * 1.0 + cohesion.x * 0.8;
particle.vy += separation.y * 1.5 + alignment.y * 1.0 + cohesion.y * 0.8;

// Speed limit
const speed = Math.sqrt(particle.vx² + particle.vy²);
if (speed > maxSpeed) {
  particle.vx = (particle.vx / speed) * maxSpeed;
  particle.vy = (particle.vy / speed) * maxSpeed;
}
```

**Leader steering:**
- Desktop: cursor position acts as a "leader" point. An additional cohesion-like force steers the flock toward the cursor. Strength depends on distance — stronger when cursor is far (the flock chases), weaker when cursor is near (the flock catches up and slows).
- Mobile: gyro tilt adds a directional force vector to all particles (same pattern as Section A gravity, but applied as a flock-wide steering bias).

**Density metric:**
Calculate average pairwise distance between all particles each frame:
```ts
const density = totalPairwiseDistance / numPairs;
```
- Low density (tight flock) → more collisions, denser sound
- High density (scattered) → fewer collisions, sparse notes
- Optional audio modulation: density → reverb wet (0.2 at tight → 0.5 at scattered). This makes dense flocks sound "close" and scattered flocks sound "distant."

**Edge wrapping:**
Instead of bouncing off edges (which breaks flock cohesion), use screen-edge wrapping: particles that exit one side appear on the opposite side. This lets the flock flow continuously.

### Visuals

- Same orb rendering
- Optional: faint direction indicator on each orb (a small tick mark in the direction of velocity, 3px, 15% opacity)
- When flock is tight: orbs overlap slightly, creating a visual cluster
- When scattered: orbs spread across the viewport

---

## Section D — Magnets

### Physics: Consonance/Dissonance Forces

Replace the uniform inter-particle attraction from Section A with interval-based forces. For each pair of particles:

1. Compute the interval in semitones between their current notes
2. Look up the consonance rating
3. Apply attraction (consonant) or repulsion (dissonant) force

**Consonance table (0 = maximally dissonant, 12 = maximally consonant):**

| Interval | Semitones | Consonance | Force |
|----------|-----------|------------|-------|
| Unison / Octave | 0 / 12 | 12 | Strong attract |
| Perfect 5th | 7 | 10 | Strong attract |
| Perfect 4th | 5 | 9 | Attract |
| Major 3rd | 4 | 8 | Attract |
| Minor 3rd | 3 | 7 | Mild attract |
| Major 6th | 9 | 6 | Mild attract |
| Minor 6th | 8 | 5 | Neutral |
| Major 2nd | 2 | 3 | Mild repel |
| Minor 7th | 10 | 2 | Repel |
| Major 7th | 11 | 1 | Strong repel |
| Tritone | 6 | 0 | Strongest repel |

**Force calculation:**
```ts
const semitones = Math.abs(noteToMidi(a.note) - noteToMidi(b.note)) % 12;
const consonance = CONSONANCE_TABLE[semitones]; // 0–12
const normalizedForce = (consonance - 6) / 6;  // -1 (repel) to +1 (attract)
const forceMagnitude = normalizedForce * MAGNET_G / (distance * distance);
```

Add `noteToMidi()` and `CONSONANCE_TABLE` to `chordData.ts`.

**Chord change reshuffling:**
When the progression advances, particles retune (same voice-leading as Section A). The critical moment: what was consonant may become dissonant. During G7, B and F form a tritone (max repel). When it changes to Cmaj7 and they retune to C and E (major 3rd), they suddenly attract. The visual snap of two orbs rushing toward each other after repelling is the star moment of this section.

**Interaction:**
- Desktop: click-drag to force two orbs together. The drag overrides magnetic forces. On release, the orbs' natural forces resume — dissonant pairs spring apart dramatically.
- Mobile: tap an orb to "pin" it in place (temporarily overrides its position). Tap again to release.
- Gyro: tilt adds a weak global directional force (same as Section A), but magnetic forces dominate.

### Visuals

- Same orb rendering
- Attraction lines: faint lines between consonant pairs (opacity proportional to consonance rating, max 8% opacity)
- Repulsion indicators: subtle zigzag line between dissonant pairs (BITTERSWEET at 6% opacity)
- On forced collision of dissonant pair: more intense brightness flash + screen-edge vibration effect (canvas translateX ±2px for 100ms)

---

## Section E — Freeze & Release

### Physics: Frozen State

This is the simplest section mechanically. The physics are identical to Section A (free-float) with one addition: a `frozen` boolean flag.

**When `frozen === true`:**
- All particle velocities are stored but positions stop updating
- No collisions are detected (no sound)
- The chord progression timer keeps running (so the musical context evolves during silence)

**When `frozen === false` (release):**
- Stored velocities are multiplied by a burst factor: `velocity *= 1.8`
- Particles scatter from their frozen positions
- Collision detection resumes → burst of sound from the scatter

**Longer freeze = more dramatic release:**
Track `frozenDuration`. On release, burst factor scales:
```ts
const burstFactor = 1.5 + Math.min(frozenDuration / 3000, 1.0) * 1.0;
// 0s freeze → 1.5x, 3s+ freeze → 2.5x
```

**Tilt while frozen:**
On mobile, tilting while frozen doesn't move the orbs — but it DOES aim the burst direction. The gyro tilt vector is stored and applied as an initial velocity offset on release. Tilt right → orbs burst right.

**Interaction:**
- Click/tap → toggle frozen state
- Space bar → toggle frozen state (desktop keyboard shortcut)

### Visuals

**Frozen state:**
- Orbs get a crystalline appearance: brighter stroke (0.9 alpha instead of 0.6), subtle inner shimmer (oscillating brightness at 3Hz)
- Background dims slightly (canvas overlay at 2% black opacity)
- Trails freeze (stop updating, existing trail fades over 500ms)
- Optional: faint radial "ice" lines emanating from each orb (4 lines, 20px long, DUN at 5%)

**Release burst:**
- All orbs get extended trails (8 positions instead of 4) for 500ms
- Full-canvas flash (white, 8% opacity, 150ms)
- Collision lines rendered at higher opacity (0.5 instead of 0.3) for 300ms

---

## Section F — Rain

### Physics: Emitter Mode

Replace static particle initialization with a continuous emitter:

**Spawning:**
- New orbs spawn at random X positions along the top edge of the canvas
- Spawn rate controlled by `density` parameter (1–15 orbs/second)
- Each new orb gets the current chord's notes assigned (round-robin through chord tones)
- Initial velocity: small random horizontal (±0.3), downward vertical (2–4 px/frame)

**Gravity:**
- Constant downward gravity: `vy += RAIN_GRAVITY * dt` (where RAIN_GRAVITY ≈ 0.08)
- No inter-particle attraction (orbs fall independently)
- Tilt on mobile adds horizontal wind: `vx += gammaNorm * WIND_FORCE * dt`

**Bottom bounce:**
- On hitting bottom edge: `vy *= -RAIN_RESTITUTION` (0.4 — lower than Section A, rain dies fast)
- Sound the note on first bottom hit (like a raindrop splash)
- After 3 bounces: orb fades out and is removed (300ms fade)

**Collision:**
- Same circle-circle detection for mid-air collisions
- Same `playDyad()` and cooldown
- Orbs that collide mid-air both deflect slightly but continue falling

**Density control:**
- Desktop: mouse Y position maps to density. Top of screen = low density (1–3/s), bottom = high (10–15/s).
- Mobile: gyro beta (forward tilt angle) maps to density. Phone level = drizzle, phone tilted forward = downpour.
- Gamma (left-right tilt) maps to wind direction.

**Particle management:**
- Maximum active particles: 40 (higher than Section A's 12 because rain needs density)
- Orbs auto-remove after 3 bounces
- If at max, stop spawning until count drops

**Chord change waves:**
When the chord changes, newly spawned orbs carry the new chord's notes. Existing falling orbs keep their old notes. This creates a visible and audible "wave" — the rain gradually shifts color as new-chord drops replace old-chord drops. The transition is organic, not sudden.

### Visuals

- Smaller orbs: radius 12–25px (rain should feel like drops, not planets)
- Same per-note colors and rendering style
- "Splash" effect on bottom hit: brief expanding ring at impact point (note color, 15% opacity, 150ms, expands to 2× radius)
- "Puddle" at bottom: accumulation of faint color where orbs have landed (1px tall rectangles at bottom edge, note color at 3% opacity, persist)
- Optional: slight vertical stretch on fast-falling orbs (1.15× scaleY)

---

## Section Configs (data/experiments.ts)

Update the experiment entry:

```ts
sections: [
  'Collision Changes',
  'Gravity Well',
  'Flock',
  'Magnets',
  'Freeze & Release',
  'Rain',
],
sectionConfigs: [
  // A — Collision Changes (existing, no changes)
  { ... },
  // B — Gravity Well
  {
    letter: 'B',
    name: 'Gravity Well',
    hint: 'Drag orbs to fling them into new orbits',
    hintMobile: 'Tilt to warp the orbits',
    hintActionMobile: 'Enable Motion',
    description: 'Orbs orbit a central mass like planets. Inner orbits carry chord tones, outer orbits carry extensions. Collisions between crossing orbits create rhythmic patterns.',
    instructions: [
      { icon: 'cursor', text: 'Drag an orb to slingshot it to a new orbit' },
      { icon: 'click', text: 'Click to add orbs to the outer ring' },
      { icon: 'eye', text: 'Inner orbits are faster — watch for crossing points' },
    ],
    instructionsMobile: [
      { icon: 'move', text: 'Tilt to offset the center (elliptical orbits)' },
      { icon: 'click', text: 'Tap to add orbs' },
      { icon: 'eye', text: 'Chord tones orbit close, extensions orbit far' },
    ],
    controls: ['speed'],
  },
  // C — Flock
  {
    letter: 'C',
    name: 'Flock',
    hint: 'Move to guide the swarm — speed controls density',
    hintMobile: 'Tilt to steer the flock',
    hintActionMobile: 'Enable Motion',
    description: 'Orbs follow flocking rules — separation, alignment, cohesion. Your cursor leads the flock. Tight flock = dense chords, scattered flock = sparse notes.',
    instructions: [
      { icon: 'cursor', text: 'Cursor is the flock leader' },
      { icon: 'move', text: 'Move fast to scatter (thin sound), slow to gather (full chord)' },
      { icon: 'click', text: 'Click to add orbs to the flock' },
    ],
    instructionsMobile: [
      { icon: 'move', text: 'Tilt to steer the flock direction' },
      { icon: 'click', text: 'Tap to add orbs' },
      { icon: 'eye', text: 'Tight flock = dense harmony, scattered = sparse' },
    ],
    controls: ['speed'],
  },
  // D — Magnets
  {
    letter: 'D',
    name: 'Magnets',
    hint: 'Drag dissonant orbs together — hear the tension',
    hintMobile: 'Tap an orb to pin it in place',
    hintActionMobile: 'Enable Motion',
    description: 'Consonant intervals attract, dissonant intervals repel. The physics IS the music theory. Watch orbs snap together on chord changes as relationships reshuffle.',
    instructions: [
      { icon: 'cursor', text: 'Drag two orbs together to force a collision' },
      { icon: 'eye', text: 'Lines show attraction (solid) and repulsion (zigzag)' },
      { icon: 'refresh', text: 'Chord changes reshuffle all magnetic relationships' },
    ],
    instructionsMobile: [
      { icon: 'click', text: 'Tap an orb to pin it, tap again to release' },
      { icon: 'move', text: 'Tilt adds a gentle directional bias' },
      { icon: 'eye', text: 'Watch the snap when chord changes resolve a tritone' },
    ],
    controls: ['speed'],
  },
  // E — Freeze & Release
  {
    letter: 'E',
    name: 'Freeze & Release',
    hint: 'Click anywhere to freeze — click again to release',
    hintMobile: 'Tap to freeze · tilt while frozen to aim the burst',
    description: 'Silence is music too. Freeze all motion — orbs hang in space, no sound. Release and they burst outward in a flurry of collisions. The longer the silence, the bigger the burst.',
    instructions: [
      { icon: 'click', text: 'Click or press Space to toggle freeze' },
      { icon: 'eye', text: 'Longer freeze = more dramatic release' },
      { icon: 'clock', text: 'Chord progression keeps running during silence' },
    ],
    instructionsMobile: [
      { icon: 'click', text: 'Tap anywhere to toggle freeze' },
      { icon: 'move', text: 'Tilt while frozen to aim the burst direction' },
      { icon: 'clock', text: 'Hold the silence as long as you want' },
    ],
    controls: ['speed'],
  },
  // F — Rain
  {
    letter: 'F',
    name: 'Rain',
    hint: 'Move mouse down to increase the downpour',
    hintMobile: 'Tilt forward for more rain · sideways for wind',
    hintActionMobile: 'Enable Motion',
    description: 'Notes fall like rain. Each drop sounds on landing. Tilt controls density — drizzle for a ballad, downpour for uptempo. Chord changes color the falling waves.',
    instructions: [
      { icon: 'move-v', text: 'Mouse Y controls rain density (top = drizzle, bottom = downpour)' },
      { icon: 'eye', text: 'Chord changes color new drops — watch the wave shift' },
      { icon: 'click', text: 'Click to add a burst of drops' },
    ],
    instructionsMobile: [
      { icon: 'move', text: 'Tilt forward for heavy rain, level for drizzle' },
      { icon: 'move', text: 'Tilt sideways for wind direction' },
      { icon: 'click', text: 'Tap for a burst of drops' },
    ],
    controls: ['speed'],
  },
],
```

**Important:** Update Section A's `letter` from `'1'` to `'A'` to match the pagination tile convention.

---

## Task List

### EXP02B.1 — Physics Mode Refactor

- [ ] Add `PhysicsMode` type to `types.ts`
- [ ] Add optional orbital/flock/magnet fields to `Particle` interface
- [ ] Refactor `useParticlePhysics` to accept a `mode` parameter
- [ ] Extract Section A's current logic into `stepFreeFloat()` — existing behavior, no changes
- [ ] `step()` branches on mode to call the appropriate step function
- [ ] All modes share the same collision detection and event emission

### EXP02B.2 — Section Switching in CollisionChanges.tsx

- [ ] Read `activeSection` from `ExperimentControlsContext`
- [ ] Map section index to `PhysicsMode`: 0→freeFloat, 1→orbit, 2→flock, 3→magnets, 4→freezeRelease, 5→rain
- [ ] On section change: clear particles, reinitialize with new mode's setup
- [ ] Chord progression does NOT reset on section switch
- [ ] Audio engine does NOT reinitialize on section switch
- [ ] Canvas clears and re-renders with new section's physics

### EXP02B.3 — Section B: Gravity Well

- [ ] Implement `stepOrbit()` in physics hook
- [ ] Kepler-like angular velocity: K / sqrt(r³)
- [ ] Orbit assignment: chord tones inner (60–100px), extensions outer (120–180px)
- [ ] Slingshot: click-drag to fling orbs to new orbit radius
- [ ] Mobile: gyro offsets orbit center (±80px X, ±60px Y)
- [ ] Collision response: radial velocity kick that decays to stable orbit
- [ ] Visual: faint orbit ring guides (DUN, 3% opacity), central glow

### EXP02B.4 — Section C: Flock

- [ ] Implement `stepFlock()` in physics hook
- [ ] Three boids rules: separation (30px), alignment (80px), cohesion (120px)
- [ ] Force weights: separation 1.5, alignment 1.0, cohesion 0.8
- [ ] Speed limit per particle
- [ ] Leader steering: cursor position (desktop) or gyro direction (mobile)
- [ ] Edge wrapping instead of edge bounce
- [ ] Density metric: average pairwise distance (optional: modulate reverb wet)

### EXP02B.5 — Section D: Magnets

- [ ] Add `noteToMidi()` and `CONSONANCE_TABLE` to `chordData.ts`
- [ ] Implement `stepMagnets()` in physics hook
- [ ] Interval-based force: consonance → attract, dissonance → repel
- [ ] Force magnitude scales with consonance rating and inverse-square distance
- [ ] Desktop: click-drag to force orbs together, release resumes natural forces
- [ ] Mobile: tap to pin/unpin an orb
- [ ] Visual: attraction lines (consonant, DUN 8%), repulsion zigzag (dissonant, BITTER 6%)
- [ ] Chord change visual: dissonant→consonant snap moment

### EXP02B.6 — Section E: Freeze & Release

- [ ] Add `frozen` state toggle to CollisionChanges.tsx
- [ ] Frozen: positions stop updating, velocities stored, no collision events
- [ ] Release: velocity burst factor (1.5x–2.5x based on frozen duration)
- [ ] Mobile: gyro tilt while frozen aims burst direction
- [ ] Desktop: Space bar toggles freeze
- [ ] Visual frozen: crystalline glow (brighter stroke, shimmer), dimmed background
- [ ] Visual release: extended trails (8 positions), canvas flash (white 8%, 150ms)
- [ ] Chord progression keeps ticking during freeze

### EXP02B.7 — Section F: Rain

- [ ] Implement `stepRain()` with emitter spawning (1–15 orbs/sec)
- [ ] Constant downward gravity (RAIN_GRAVITY ≈ 0.08)
- [ ] Bottom bounce with 0.4 restitution, sound on first hit
- [ ] 3-bounce lifetime, then fade out (300ms)
- [ ] Max active particles: 40
- [ ] Desktop: mouse Y → density. Mobile: beta → density, gamma → wind
- [ ] Chord change waves: new drops carry new chord, old drops keep old chord
- [ ] Visual: smaller orbs (12–25px), splash rings, puddle accumulation
- [ ] Tap/click: burst of 5 drops at tap position

### EXP02B.8 — Experiment Registration Update

- [ ] Update `sections` array in `data/experiments.ts` (6 entries)
- [ ] Update `sectionConfigs` with all 6 section configs
- [ ] Update Section A letter from `'1'` to `'A'`
- [ ] Verify ExperimentFrame renders 6 pagination tiles (A–F)
- [ ] Verify section transition loader works between sections
- [ ] Verify settings panel shows correct description/instructions per section

### EXP02B.9 — Build & QA

- [ ] `npm run build` — zero errors
- [ ] Test each section independently: physics, visuals, audio, interaction
- [ ] Test section switching: particles reset, audio continues, chord progresses
- [ ] Test mobile gyro on each section
- [ ] Test gyro fallback (touch) on each section
- [ ] Test "Enable Motion" action on sections that need it (B, C, D, F)
- [ ] Test Freeze & Release: freeze, wait, release burst. Space bar.
- [ ] Test Rain density control (mouse Y desktop, beta mobile)
- [ ] Test Magnets: watch tritone resolution on G7 → Cmaj7 change
- [ ] Test Experiment 01 (Generative Typography) is unaffected
- [ ] Verify 60fps across all sections on desktop and mobile
- [ ] Test `prefers-reduced-motion`: disable trails/glow, keep audio

---

## Acceptance Criteria

1. Six pagination tiles (A–F) render in the bottom bar
2. Section transition loader (spinning arrow) plays between section switches
3. Each section has distinct physics behavior visible on entry
4. Collision audio works in all sections (same Tone.js engine)
5. Chord progression runs continuously across section switches
6. Section B: orbs orbit, inner faster than outer, slingshot works
7. Section C: flock contracts/expands, cursor/tilt leads the swarm
8. Section D: consonant pairs attract, dissonant repel, chord change reshuffles
9. Section E: tap freezes, tap releases with burst, longer freeze = bigger burst
10. Section F: rain falls continuously, density controllable, splash on landing
11. Mobile gyro works per-section (gravity well, flock steer, magnet bias, burst aim, rain wind)
12. Settings panel shows correct description/instructions for each section
13. "Enable Motion" inline action works on sections B, C, D, F
14. 60fps on desktop and mobile across all sections
15. `npm run build` — zero errors
16. Experiment 01 (Generative Typography) is completely unaffected

---

## Files Created / Modified

| File | Action | Notes |
|------|--------|-------|
| `components/experiments/CollisionChanges/types.ts` | **Edit** | Add PhysicsMode type, optional orbit/flock/magnet Particle fields |
| `components/experiments/CollisionChanges/useParticlePhysics.ts` | **Major edit** | Add mode param, stepOrbit, stepFlock, stepMagnets, stepRain functions |
| `components/experiments/CollisionChanges/CollisionChanges.tsx` | **Major edit** | Section switching, mode-based initialization, freeze toggle, rain emitter |
| `components/experiments/CollisionChanges/CollisionChanges.module.css` | **Minor edit** | Frozen state visual styles if needed |
| `components/experiments/CollisionChanges/chordData.ts` | **Edit** | Add noteToMidi(), CONSONANCE_TABLE for Magnets section |
| `data/experiments.ts` | **Edit** | Update sections array (6), sectionConfigs (6), fix letter '1' → 'A' |

---

## Builder Notes

_To be filled in by the builder after implementation._

- Deviations from spec:
- Physics tuning per section (orbit K, flock weights, magnet G, rain gravity):
- Section switching approach (reset strategy, particle recycling):
- Freeze & Release: burst factor values:
- Rain: spawn rate range, max particle count:
- Performance notes per section:
- Known issues:
