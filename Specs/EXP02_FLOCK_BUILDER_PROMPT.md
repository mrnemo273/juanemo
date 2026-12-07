# Builder Prompt — EXP-02 Section D: Flock

## What You're Building

Add Section D ("Flock") to the Code Chords experiment. Seven orbs follow boids flocking rules — separation, alignment, cohesion. The user's cursor (desktop) or tilt (mobile) leads the swarm. Tight clusters create dense collisions and rich chords; scattered orbs play sparse isolated notes.

Fourth section in Code Chords, after Collision Changes (A), Piano Split (B), and Gravity Well (C).

---

## Before You Start

Read these files in order:

| File | Why |
|------|-----|
| `components/experiments/CollisionChanges/GravityWell.tsx` | **Your template.** Follow this component's structure: standalone canvas, own RAF loop, chord dropdown, mono audio path. |
| `components/experiments/CollisionChanges/CodeChordsSwitch.tsx` | Where you register Section D |
| `components/experiments/CollisionChanges/CollisionChanges.tsx` | Section A — reference for chord dropdown markup and audio hookup patterns |
| `components/experiments/CollisionChanges/audioEngine.ts` | Audio API — `playDyad()`, `playNote()`, `playChordStrum()`, `startMetronome()`, etc. |
| `components/experiments/CollisionChanges/useChordProgression.ts` | `jumpToChord(index)`, `PROGRESSION`, `voiceLeadAssignment()` |
| `components/experiments/CollisionChanges/chordData.ts` | Chord data, colors, voice leading |
| `components/experiments/CollisionChanges/types.ts` | Particle interface |
| `data/experiments.ts` | Experiment registration |
| `Specs/EXP02_FLOCK.md` | Full spec |

---

## Critical: Builder Realities from Sections A–C

**Follow these exactly. Every previous section established these patterns.**

1. **Chords are user-driven only.** No auto-advance. User picks from custom dropdown. `jumpToChord(index)`.

2. **Audio starts on first chord pick.** `handleAudioStart()` → `initAudio()` → `startMetronome()`.

3. **Custom dropdown** (bone/cream overlay). Reuse CSS classes from `CollisionChanges.module.css`.

4. **Georgia italic chord label.** Canvas-rendered, centered, 6% opacity, 16% flash on chord change (200ms).

5. **Pass-through collisions.** Overlapping orbs glow brighter + fire `playDyad()` with 600ms cooldown. **No physical separation, no velocity changes.** This was established in Section C — physical bounce response caused jitter. For Flock, boids forces control all movement.

6. **No edge bounce audio.** Section C removed it. Flock uses edge wrapping instead of bouncing, so this doesn't apply at all.

7. **Pause when settings open.** `controlsRef.current.paused` skips physics step.

8. **Spawn spring animation.** `spawnScale = 1 - 0.7 * exp(-6t) * cos(t * π * 2.5)` over 250ms.

9. **Viewport-responsive orb sizing.** Follow Section C's `updateLocalOrbSizes()` pattern — duplicate the size calculation locally.

10. **No hint text.** Empty strings for `hint`, `hintMobile`, `hintActionMobile` in section config.

11. **Mono synth path.** Use `playDyad`, `playNote`, `playChordStrum` (not the stereo variants from Section B).

12. **Chord strum on selection.** `playChordStrum(frequencies)` — arpeggiated, 70ms stagger.

13. **Metronome.** `startMetronome()` on first chord pick, `setMetronomeTempo()` / `setMetronomeTimeSignature()` on control changes, `stopMetronome()` on unmount.

14. **NOTE_COLORS map.** Section C introduced a direct `NOTE_COLORS` map (note string → hex color) rather than going through `HARMONIC_COLORS`. Follow the same pattern.

---

## Architecture

### Create Flock.tsx

Copy `GravityWell.tsx` as your starting point. Replace the orbital physics (`stepOrbital`, `KEPLER_K`, orbit radii, slingshot drag) with boids physics. Keep everything else: canvas setup, RAF loop, chord dropdown, audio hookup, collision detection, chord label rendering.

### Register in CodeChordsSwitch

```typescript
import Flock from './Flock';

export default function CodeChordsSwitch() {
  const { activeSection } = useContext(ExperimentControlsContext);
  if (activeSection === 3) return <Flock />;
  if (activeSection === 2) return <GravityWell />;
  if (activeSection === 1) return <PianoSplit />;
  return <CollisionChanges />;
}
```

### Register in data/experiments.ts

Add `'Flock'` to `sections` array at index 3. Add section config to `codeChordsSectionConfigs` at index 3.

---

## Physics: Boids Implementation

### Constants

```typescript
// Desktop
const SEPARATION_RADIUS = 50;
const ALIGNMENT_RADIUS = 120;
const COHESION_RADIUS = 200;

// Mobile (tighter for small viewports)
const SEPARATION_RADIUS_MOBILE = 35;
const ALIGNMENT_RADIUS_MOBILE = 80;
const COHESION_RADIUS_MOBILE = 140;

// Force weights
const SEPARATION_WEIGHT = 2.0;   // Strongest — prevents overlap
const ALIGNMENT_WEIGHT = 1.0;    // Smooths direction
const COHESION_WEIGHT = 0.8;     // Holds flock together

// Leader force
const LEADER_WEIGHT = 0.12;      // Cursor/touch attraction
const TILT_FORCE = 0.08;         // Gyro directional bias

const MAX_SPEED = 3.0;
const MAX_FORCE = 0.15;
```

### Step function

For each particle, calculate three steering vectors from its neighbors, then apply weighted sum. Then apply leader steering (cursor or tilt). Clamp to MAX_SPEED. Update position.

```typescript
function stepBoids(
  particles: Particle[],
  dt: number,
  leaderX: number | null,
  leaderY: number | null,
  gyroGx: number,
  gyroGy: number,
  isMobile: boolean,
) {
  const sepR = isMobile ? SEPARATION_RADIUS_MOBILE : SEPARATION_RADIUS;
  const aliR = isMobile ? ALIGNMENT_RADIUS_MOBILE : ALIGNMENT_RADIUS;
  const cohR = isMobile ? COHESION_RADIUS_MOBILE : COHESION_RADIUS;

  for (const p of particles) {
    let sepX = 0, sepY = 0, sepCount = 0;
    let aliX = 0, aliY = 0, aliCount = 0;
    let cohX = 0, cohY = 0, cohCount = 0;

    for (const other of particles) {
      if (other.id === p.id) continue;
      const dx = other.x - p.x;
      const dy = other.y - p.y;
      const dist = Math.sqrt(dx * dx + dy * dy);

      if (dist < sepR && dist > 0) {
        sepX -= dx / dist;
        sepY -= dy / dist;
        sepCount++;
      }
      if (dist < aliR) {
        aliX += other.vx;
        aliY += other.vy;
        aliCount++;
      }
      if (dist < cohR) {
        cohX += other.x;
        cohY += other.y;
        cohCount++;
      }
    }

    if (sepCount > 0) { sepX /= sepCount; sepY /= sepCount; }
    if (aliCount > 0) {
      aliX = aliX / aliCount - p.vx;
      aliY = aliY / aliCount - p.vy;
    }
    if (cohCount > 0) {
      cohX = cohX / cohCount - p.x;
      cohY = cohY / cohCount - p.y;
    }

    // Weighted sum
    p.vx += sepX * SEPARATION_WEIGHT + aliX * ALIGNMENT_WEIGHT + cohX * COHESION_WEIGHT;
    p.vy += sepY * SEPARATION_WEIGHT + aliY * ALIGNMENT_WEIGHT + cohY * COHESION_WEIGHT;

    // Leader steering (cursor or touch)
    if (leaderX !== null && leaderY !== null) {
      const ldx = leaderX - p.x;
      const ldy = leaderY - p.y;
      const ldist = Math.sqrt(ldx * ldx + ldy * ldy);
      if (ldist > 1) {
        const strength = Math.min(ldist / 300, 1.0) * LEADER_WEIGHT;
        p.vx += (ldx / ldist) * strength;
        p.vy += (ldy / ldist) * strength;
      }
    }

    // Tilt force (mobile)
    p.vx += gyroGx * TILT_FORCE;
    p.vy += gyroGy * TILT_FORCE;

    // Clamp speed
    const speed = Math.sqrt(p.vx * p.vx + p.vy * p.vy);
    if (speed > MAX_SPEED) {
      p.vx = (p.vx / speed) * MAX_SPEED;
      p.vy = (p.vy / speed) * MAX_SPEED;
    }

    // Update position
    p.x += p.vx * dt;
    p.y += p.vy * dt;
  }
}
```

### Edge wrapping

After updating positions, wrap orbs around the viewport edges:

```typescript
for (const p of particles) {
  if (p.x < -p.radius) p.x = canvasW + p.radius;
  else if (p.x > canvasW + p.radius) p.x = -p.radius;
  if (p.y < -p.radius) p.y = canvasH + p.radius;
  else if (p.y > canvasH + p.radius) p.y = -p.radius;
}
```

### Collision detection

Same pass-through approach as Section C:

```typescript
for (let i = 0; i < particles.length; i++) {
  for (let j = i + 1; j < particles.length; j++) {
    const a = particles[i], b = particles[j];
    const dx = b.x - a.x, dy = b.y - a.y;
    const dist = Math.sqrt(dx * dx + dy * dy);
    const minDist = a.radius + b.radius;
    if (dist < minDist) {
      // Glow — increase brightness proportional to overlap
      const overlap = 1 - dist / minDist;
      a.brightness = Math.max(a.brightness, overlap);
      b.brightness = Math.max(b.brightness, overlap);

      // Audio — with cooldown
      const pairKey = `${a.id}-${b.id}`;
      if (!cooldownMap[pairKey] || now - cooldownMap[pairKey] > COLLISION_COOLDOWN) {
        const velocity = Math.min(overlap * 2, 1.0);
        playDyad(a.frequency, b.frequency, velocity);
        cooldownMap[pairKey] = now;
        // Store collision event for line rendering
        collisionEvents.push({ ... });
      }
    }
  }
}
```

No physical separation. No velocity changes from collisions. Boids forces handle all movement.

---

## Initial Particle Placement

On mount (and on chord change via retuneParticles), place 7 orbs in a loose cluster near the center of the canvas. Randomize positions within a 100px radius of center, with small random velocities.

```typescript
function initFlockParticles(chord, canvasW, canvasH) {
  const cx = canvasW / 2;
  const cy = canvasH / 2;
  return chord.notes.map((note, i) => ({
    ...baseParticle(note, chord),
    x: cx + (Math.random() - 0.5) * 200,
    y: cy + (Math.random() - 0.5) * 200,
    vx: (Math.random() - 0.5) * 1.5,
    vy: (Math.random() - 0.5) * 1.5,
  }));
}
```

On chord change: retune notes in place (same voice-leading lerp as other sections). Do NOT reposition — the flock keeps its spatial structure.

---

## Canvas Rendering

Draw in order:

1. **Clear** with gunmetal background
2. **Flock density halo** (if average pairwise distance < 80px) — circle around the flock centroid, radius = max distance from centroid + 20px, DUN at 3% opacity
3. **Collision lines** between overlapping pairs (200ms fade, same as Section C)
4. **Orbs** — flat fill + vibrant stroke + note label + spawn spring scale. Direction tick: 4px line from orb edge in direction of velocity, DUN at 12%
5. **Chord label** — Georgia italic, centered, 6% opacity (16% flash)
6. **Chord dropdown** — HTML overlay

---

## Build Order

1. **Create `Flock.tsx`** — copy `GravityWell.tsx` structure. Strip orbital physics (KEPLER_K, orbit radii, orbit rings, slingshot drag).
2. **Implement boids physics** — separation, alignment, cohesion. Get 7 orbs flocking with edge wrapping.
3. **Add leader steering** — cursor position on desktop, touch/tilt on mobile.
4. **Add pass-through collision detection** — glow + `playDyad()` with cooldown.
5. **Add chord dropdown** — same custom dropdown. On pick: retune notes, play strum.
6. **Add direction ticks** — 4px velocity indicator on each orb.
7. **Add flock density halo** — calculate centroid + average distance, render soft circle when tight.
8. **Register in `CodeChordsSwitch.tsx`** and `data/experiments.ts`.
9. **Test & polish** — verify 60fps, test section transitions, test deep link `#D`, test edge wrapping.

---

## What NOT to Do

- Do NOT use physical collision response (bounce, separation, velocity kicks). Pass-through only.
- Do NOT use edge bouncing. Use edge wrapping.
- Do NOT add click/drag interaction. The cursor is a passive leader, not a grab tool. This differentiates Flock from Gravity Well's slingshot.
- Do NOT modify existing Section A, B, or C components.
- Do NOT use stereo synth path. Use mono (`playDyad`, `playNote`, `playChordStrum`).
- Do NOT auto-advance chords. User picks from dropdown.
- Do NOT add hint text to the section config. Keep hints empty.

---

## Acceptance Criteria

1. Tile D appears in pagination bar (A, B, C, D)
2. Seven orbs move as a flock — visible separation/alignment/cohesion behavior
3. Flock clusters when cursor is slow/stationary, stretches when cursor moves fast
4. Edge wrapping works — orbs exiting one side appear on the opposite
5. Desktop: cursor acts as flock leader
6. Mobile: tilt steers flock direction
7. Mobile: touch acts as leader point
8. Pass-through collisions — overlapping orbs glow + fire `playDyad()` (no physical bounce)
9. 600ms collision cooldown per pair
10. Custom chord dropdown — retunes orbs, plays chord strum
11. Georgia italic chord label at 6% opacity, 16% flash on change
12. Direction tick marks on each orb (4px, DUN 12%)
13. Flock density halo when tightly clustered (DUN 3%)
14. Collision lines between overlapping pairs (200ms fade)
15. Metronome starts on first chord pick
16. Pause when settings panel opens
17. Spawn spring animation on initial orb placement
18. Viewport-responsive orb sizing
19. Section transition works to/from D
20. Deep link `#D` loads Flock directly
21. Sections A, B, C still work identically
22. `npm run build` — zero errors
23. 60fps on desktop and mobile
