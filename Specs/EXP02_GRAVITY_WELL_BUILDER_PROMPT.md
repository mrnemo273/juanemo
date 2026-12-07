# Builder Prompt — EXP-02 Section C: Gravity Well

## What You're Building

Add Section C ("Gravity Well") to the Code Chords experiment. Orbs orbit a central mass in circular paths. Inner orbits are faster (Kepler's law). Collisions happen when orbits cross. The user picks chords from a dropdown — orbs retune and spiral to new radii.

This is the third section in Code Chords, after Section A (Collision Changes) and Section B (Piano Split).

---

## Before You Start

Read these files in order:

| File | Why |
|------|-----|
| `components/experiments/CollisionChanges/CodeChordsSwitch.tsx` | This is where you register Section C |
| `components/experiments/CollisionChanges/PianoSplit.tsx` | **Your template** — follow this pattern (standalone component, own canvas + physics loop) |
| `components/experiments/CollisionChanges/CollisionChanges.tsx` | Section A — chord dropdown, audio hookup, edge bounces, spawn spring, pause support |
| `components/experiments/CollisionChanges/audioEngine.ts` | Audio API — `initAudio()`, `playDyad()`, `playNote()`, `playChordStrum()`, `startMetronome()`, etc. |
| `components/experiments/CollisionChanges/useChordProgression.ts` | Chord API — `jumpToChord(index)`, `PROGRESSION`, `voiceLeadAssignment()` |
| `components/experiments/CollisionChanges/chordData.ts` | Chord data, colors, voice leading |
| `components/experiments/CollisionChanges/types.ts` | Particle, Chord, CollisionEvent interfaces |
| `data/experiments.ts` | Experiment registration — sections array + sectionConfigs |
| `Specs/EXP02_GRAVITY_WELL.md` | Full spec with all details |

---

## Critical: Builder Realities

These patterns were established by the Section A and B builders. **Do not deviate from them.**

1. **Chords are user-driven only.** No auto-advancing timer. The user picks chords from a custom dropdown. Use `jumpToChord(index)`.

2. **Audio starts on first chord pick.** Call `initAudio()` then `startMetronome()` inside a `handleAudioStart()` function, triggered by the first chord dropdown interaction.

3. **Custom dropdown, not native `<select>`.** Bone/cream overlay. Reuse the CSS classes from `CollisionChanges.module.css` (`.chordDropdown`, `.chordToggle`, `.chordMenu`, `.chordOption`). Import the same module.

4. **Georgia italic chord label on canvas.** Centered, 6% opacity, flashes to 16% on chord change (200ms duration).

5. **Edge bounce audio.** When an orb's orbit carries it into the canvas edge, call `playNote(frequency, velocity)`. Use the `edgeBouncesRef` pattern — collect bounces during physics step, play them in the RAF render phase.

6. **Pause when settings open.** Check `controlsRef.current.paused` at the top of the physics step. If true, skip the step entirely. ExperimentFrame sets `paused: panelOpen`.

7. **Spawn spring animation.** `spawnScale = 1 - 0.7 * exp(-6t) * cos(t * π * 2.5)` over 250ms. Apply as a radius multiplier during rendering.

8. **Viewport-responsive orb sizing.** Call `setOrbSizes(window.innerWidth)` on mount and on resize.

9. **Chord strum on selection.** Call `playChordStrum(frequencies)` when the user picks a chord — arpeggiated notes, 70ms stagger, sorted low-to-high.

10. **Metronome.** NoiseSynth + bandpass 4kHz. Call `startMetronome()` on first chord pick, `setMetronomeTempo(bpm)` and `setMetronomeTimeSignature(ts)` when controls change, `stopMetronome()` on unmount.

---

## Architecture

### Standalone component pattern

Create `GravityWell.tsx` as a standalone component — **NOT** a mode flag on the existing physics hook. This follows the pattern established by `PianoSplit.tsx`:

- Own canvas element
- Own RAF loop
- Own particle array (via useRef, not useState)
- Imports from shared modules: `audioEngine.ts`, `chordData.ts`, `useChordProgression.ts`, `types.ts`
- Imports CSS from `CollisionChanges.module.css` (shared dropdown styles)

### Register in CodeChordsSwitch

```typescript
import GravityWell from './GravityWell';

export default function CodeChordsSwitch() {
  const { activeSection } = useContext(ExperimentControlsContext);
  if (activeSection === 2) return <GravityWell />;
  if (activeSection === 1) return <PianoSplit />;
  return <CollisionChanges />;
}
```

### Register in data/experiments.ts

Add `'Gravity Well'` to the `sections` array (index 2) and add the section config to `codeChordsSectionConfigs` (index 2).

---

## Physics Implementation

### Orbital state per particle

Extend the Particle interface in `types.ts` with optional orbital fields:

```typescript
// Add to Particle interface
orbitRadius?: number;
angularVelocity?: number;
angle?: number;
targetOrbitRadius?: number;
```

### Kepler constant and orbit assignment

```typescript
const KEPLER_K = 800; // Tuning constant — adjust until inner orbits feel noticeably faster

// Orbit radii by chord tone role (7 orbs):
const ORBIT_RADII: Record<ChordTone | 'octaveRoot' | 'extra5th', [number, number]> = {
  root:       [60, 70],
  '3rd':      [80, 90],
  '5th':      [100, 110],
  '7th':      [120, 130],
  'extra5th': [135, 145],
  '9th':      [145, 155],
  octaveRoot: [165, 175],
};

function assignOrbitRadius(chordTone: ChordTone): number {
  const [min, max] = ORBIT_RADII[chordTone] ?? [100, 120];
  return min + Math.random() * (max - min);
}

function keplerAngularVelocity(radius: number): number {
  return KEPLER_K / Math.pow(radius, 1.5);
}
```

### Physics step (per frame)

```typescript
function stepOrbital(particles: Particle[], dt: number, centerX: number, centerY: number) {
  for (const p of particles) {
    if (!p.orbitRadius || !p.angularVelocity || p.angle === undefined) continue;

    // Smooth orbit radius transitions (chord change spiraling)
    if (p.targetOrbitRadius && Math.abs(p.orbitRadius - p.targetOrbitRadius) > 1) {
      p.orbitRadius += (p.targetOrbitRadius - p.orbitRadius) * 0.05;
      p.angularVelocity = keplerAngularVelocity(p.orbitRadius);
    }

    // Advance angle
    p.angle += p.angularVelocity * dt;

    // Position from polar → cartesian
    p.x = centerX + p.orbitRadius * Math.cos(p.angle);
    p.y = centerY + p.orbitRadius * Math.sin(p.angle);
  }
}
```

### Collision detection

Same circle-circle collision as Section A. Loop through all pairs, check `distance < radiusA + radiusB`, fire collision event with `playDyad()`. Same 600ms cooldown per pair.

After collision: both orbs get a small radial velocity kick. Implement this as a temporary `orbitRadius` perturbation (±5px) that decays back to the target over ~1s:

```typescript
// After collision:
p.orbitRadius += (Math.random() > 0.5 ? 5 : -5);
// The targetOrbitRadius lerp in stepOrbital will bring it back
```

### Edge bounces

When `p.x < p.radius || p.x > canvasW - p.radius || p.y < p.radius || p.y > canvasH - p.radius`, the orb has hit the canvas edge. Collect edge bounces into `edgeBouncesRef` and play them in the render phase (same pattern as Section A).

For orbital physics, edge bounces happen naturally when:
- Orbit center is offset (via mobile tilt) and a large orbit clips the viewport
- Or on small viewports where outer orbits extend past canvas bounds

On edge hit: clamp position, reflect the angle (approximate: `p.angle = Math.PI - p.angle` for horizontal edges, `p.angle = -p.angle` for vertical edges).

### Orbit center offset (mobile tilt)

```typescript
// In the RAF loop, after reading gyro:
const tiltOffsetX = gyro.gammaNorm * 80; // ±80px
const tiltOffsetY = gyro.betaNorm * 60;  // ±60px
const centerX = canvasW / 2 + tiltOffsetX;
const centerY = canvasH / 2 + tiltOffsetY;
```

---

## Slingshot Interaction (Desktop)

```typescript
// State for drag interaction:
const dragRef = useRef<{
  particleId: string;
  startX: number;
  startY: number;
} | null>(null);

// On mousedown on an orb:
// - Set dragRef with particle ID and start position
// - Remove the particle from orbital stepping (freeze its orbit)

// On mousemove while dragging:
// - Move the dragged orb to cursor position
// - Render a direction line from orb to cursor (DUN at 10%)

// On mouseup:
// - Calculate drag distance
// - Map distance to new orbit radius:
//   newRadius = clamp(distanceFromCenter, 50, 180)
// - Set particle.targetOrbitRadius = newRadius
// - Set particle.angle = Math.atan2(y - centerY, x - centerX)
// - Resume orbital stepping
// - Orb spirals to new orbit via the lerp in stepOrbital
```

---

## Canvas Rendering

The render loop draws (in order):

1. **Clear** canvas with gunmetal background
2. **Orbit ring guides** — circle at each unique orbit radius, DUN at 3% opacity, 1px stroke
3. **Central glow** — radial gradient at orbit center, DUN at 5% opacity, 60px radius
4. **Slingshot direction line** (if dragging) — thin line from orb to cursor, DUN at 10%
5. **Collision lines** — same as Section A (between colliding pairs, 200ms fade)
6. **Orbs** — same rendering as Section A:
   - Fill with note color (flat)
   - Vibrant stroke (1.5px)
   - Note label inside (DM Sans, white at 60%)
   - Spawn spring scale multiplier for new orbs
7. **Chord label** — Georgia italic, centered, 6% opacity (16% flash)
8. **Chord dropdown** — HTML overlay (same as Section A, not canvas-rendered)

---

## Build Order

1. **Create `GravityWell.tsx`** — start by copying the structure of `PianoSplit.tsx` (canvas setup, RAF loop, chord dropdown, audio hookup). Strip out the split-screen and stereo logic.
2. **Implement orbital physics** — replace free-float with `stepOrbital()`. Get 7 orbs orbiting a center point. Verify inner orbits are faster.
3. **Add collision detection** — same circle-circle check as Section A. Wire to `playDyad()`.
4. **Add chord dropdown** — same custom dropdown as Section A. On chord pick: retune orbs, set `targetOrbitRadius`, play strum.
5. **Add orbit visuals** — ring guides, central glow, chord label.
6. **Add slingshot** — mousedown/mousemove/mouseup on orbs. Direction line while dragging.
7. **Add mobile tilt** — offset orbit center by gyro values. Add touch attractor.
8. **Add edge bounce audio** — detect canvas boundary collisions, play `playNote()`.
9. **Register in `CodeChordsSwitch.tsx`** and `data/experiments.ts`.
10. **Test & polish** — verify 60fps, test section transitions, test deep link `#C`.

---

## What NOT to Do

- Do NOT refactor `useParticlePhysics.ts` with a mode enum. Keep it as Section A's physics. Gravity Well has its own physics loop.
- Do NOT modify `CollisionChanges.tsx` or `PianoSplit.tsx`.
- Do NOT add stereo synths — Gravity Well uses the mono synth path (`playDyad`, `playNote`, `playChordStrum`).
- Do NOT auto-advance chords. User picks from the dropdown only.
- Do NOT use native `<select>` for the chord dropdown.
- Do NOT change the Particle interface in a way that breaks Sections A and B — add optional fields only.

---

## Acceptance Criteria

1. Tile C appears in pagination bar (A, B, C)
2. Seven orbs orbit a central point with visible speed differences (inner faster)
3. Collision audio fires when orbits cross
4. Custom chord dropdown works — retunes orbs, spirals to new radii
5. Chord strum on selection (arpeggiated, 70ms stagger)
6. Georgia italic chord label at 6% opacity, 16% flash on change
7. Desktop: click-drag slingshots orb to new orbit radius
8. Desktop: cursor gently attracts nearby orbs
9. Mobile: tilt offsets orbit center (elliptical paths)
10. Mobile: touch attracts nearby orbs
11. Orbit ring guides visible (DUN, 3% opacity)
12. Central glow at orbit center (DUN, 5% opacity)
13. Edge bounce audio when orbits clip canvas boundary
14. Metronome starts on first chord pick
15. Pause when settings panel opens
16. Spawn spring animation on initial orb placement
17. Viewport-responsive orb sizing
18. Section transition works to/from C
19. Deep link `#C` loads Gravity Well directly
20. Sections A and B still work identically
21. `npm run build` — zero errors
22. 60fps on desktop and mobile
