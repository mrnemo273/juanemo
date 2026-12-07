# EXP-02 Section D: Flock — Boids Algorithm

**Status:** 🔲 TODO
**Section letter:** D (fourth section in Code Chords)
**Slug:** `code-chords` (same experiment, new section)
**Depends on:** Section A (✅), Section B (✅), Section C (✅), Deep Linking (✅)

---

## Summary

Orbs follow flocking rules — separation, alignment, cohesion — forming a swarm that moves as one organism. The user's cursor (desktop) or tilt (mobile) leads the flock. A tight flock means dense collisions and rich chord textures; a scattered flock means sparse, isolated notes. The flock uses edge wrapping instead of bouncing, so it flows continuously across the viewport.

This section contrasts with Section C (Gravity Well) by replacing structured orbits with emergent collective behavior. Same chord progression, same audio engine, same per-note colors.

---

## Architecture: Standalone Component

Follows the established pattern from Sections B and C:

```typescript
// CodeChordsSwitch.tsx
if (activeSection === 3) return <Flock />;
if (activeSection === 2) return <GravityWell />;
if (activeSection === 1) return <PianoSplit />;
return <CollisionChanges />;
```

`Flock.tsx` is a standalone component with its own canvas, RAF loop, and particle management. Imports from shared modules: `audioEngine.ts`, `chordData.ts`, `useChordProgression.ts`, `types.ts`. Imports CSS from `CollisionChanges.module.css` (shared dropdown styles).

---

## Builder Reality (from Sections A, B, and C)

| # | Reality | Impact on Flock |
|---|---------|-----------------|
| R.1 | **Chords are user-driven only.** No auto-advance. `jumpToChord(index)` via custom dropdown. | Same dropdown UI. |
| R.2 | **Audio starts on first chord pick.** `initAudio()` → `startMetronome()` on first dropdown interaction. | Same `handleAudioStart()` pattern. |
| R.3 | **Custom dropdown** (bone/cream overlay). Reuse `.chordDropdown` classes from `CollisionChanges.module.css`. | Same dropdown. |
| R.4 | **Georgia italic chord label** on canvas at 6% opacity, 16% flash on chord change (200ms). | Same label. |
| R.5 | **No edge bounce audio.** Section C builder removed it — caused orbs to get stuck. | Flock uses edge wrapping (not bouncing at all), so this doesn't apply. |
| R.6 | **Pause when settings open.** `controlsRef.current.paused` skips physics step. | Same pause guard. |
| R.7 | **Spawn spring animation.** `spawnScale = 1 - 0.7 * exp(-6t) * cos(t * π * 2.5)` over 250ms. | Same spawn animation. |
| R.8 | **Viewport-responsive orb sizing.** `setOrbSizes(viewportWidth)`. Section C duplicated the size calculation locally (`updateLocalOrbSizes`). | Follow Section C's pattern. |
| R.9 | **No hint text.** Sections A, B, C all have empty `hint`/`hintMobile` strings. The dropdown is self-explanatory. | Same — empty hints. |
| R.10 | **Pass-through collisions** (from Section C). Overlapping orbs glow brighter and trigger audio, but no physical separation or velocity changes. | Flock should use the same approach — pass-through collisions with audio + glow. No physical bounce response. Boids forces control movement, not collision response. |
| R.11 | **Chord strum on selection.** `playChordStrum(frequencies)` — arpeggiated, 70ms stagger, sorted low-to-high. | Same strum. |
| R.12 | **Metronome.** NoiseSynth + bandpass 4kHz, Tone.Transport with swing 0.66. | Same metronome lifecycle. |
| R.13 | **Mobile-specific sizing.** Section C used tighter orbit radii on mobile. | Flock should use tighter separation/alignment/cohesion radii on mobile for better behavior on small viewports. |
| R.14 | **Mono synth path.** Section C uses `playDyad`, `playNote`, `playChordStrum` (mono). Section B uses stereo variants. | Flock uses mono path (like Sections A and C). |

---

## Physics: Boids Algorithm

### Three rules per frame per particle

**1. Separation** — steer away from neighbors closer than `separationRadius`.
Force is inversely proportional to distance (closer = stronger push).

**2. Alignment** — steer toward the average velocity direction of neighbors within `alignmentRadius`.

**3. Cohesion** — steer toward the average position of neighbors within `cohesionRadius`.

```typescript
// Desktop radii:
const SEPARATION_RADIUS = 50;   // Orbs push apart when this close
const ALIGNMENT_RADIUS = 120;   // Match velocity of neighbors this close
const COHESION_RADIUS = 200;    // Pull toward center of neighbors this close

// Mobile radii (tighter for smaller viewport):
const SEPARATION_RADIUS_MOBILE = 35;
const ALIGNMENT_RADIUS_MOBILE = 80;
const COHESION_RADIUS_MOBILE = 140;

// Force weights (tune these):
const SEPARATION_WEIGHT = 2.0;   // Strongest — prevents overlap
const ALIGNMENT_WEIGHT = 1.0;    // Medium — smooths motion
const COHESION_WEIGHT = 0.8;     // Weakest — holds flock together

const MAX_SPEED = 3.0;           // Speed cap
const MAX_FORCE = 0.15;          // Steering force cap per frame
```

### Per-particle step

```typescript
function stepBoids(particles: Particle[], dt: number) {
  for (const p of particles) {
    const separation = { x: 0, y: 0 };
    const alignment = { x: 0, y: 0 };
    const cohesion = { x: 0, y: 0 };
    let sepCount = 0, aliCount = 0, cohCount = 0;

    for (const other of particles) {
      if (other.id === p.id) continue;
      const dx = other.x - p.x;
      const dy = other.y - p.y;
      const dist = Math.sqrt(dx * dx + dy * dy);

      if (dist < SEPARATION_RADIUS && dist > 0) {
        separation.x -= dx / dist;
        separation.y -= dy / dist;
        sepCount++;
      }
      if (dist < ALIGNMENT_RADIUS) {
        alignment.x += other.vx;
        alignment.y += other.vy;
        aliCount++;
      }
      if (dist < COHESION_RADIUS) {
        cohesion.x += other.x;
        cohesion.y += other.y;
        cohCount++;
      }
    }

    // Normalize and weight
    if (sepCount > 0) {
      separation.x /= sepCount;
      separation.y /= sepCount;
    }
    if (aliCount > 0) {
      alignment.x /= aliCount;
      alignment.y /= aliCount;
      // Steer toward average velocity
      alignment.x -= p.vx;
      alignment.y -= p.vy;
    }
    if (cohCount > 0) {
      cohesion.x = cohesion.x / cohCount - p.x;
      cohesion.y = cohesion.y / cohCount - p.y;
    }

    // Apply weighted forces
    p.vx += separation.x * SEPARATION_WEIGHT + alignment.x * ALIGNMENT_WEIGHT + cohesion.x * COHESION_WEIGHT;
    p.vy += separation.y * SEPARATION_WEIGHT + alignment.y * ALIGNMENT_WEIGHT + cohesion.y * COHESION_WEIGHT;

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

### Edge wrapping (not bouncing)

When an orb exits one side of the canvas, it appears on the opposite side. This preserves flock cohesion and creates continuous flow.

```typescript
if (p.x < -p.radius) p.x = canvasW + p.radius;
if (p.x > canvasW + p.radius) p.x = -p.radius;
if (p.y < -p.radius) p.y = canvasH + p.radius;
if (p.y > canvasH + p.radius) p.y = -p.radius;
```

### Leader steering

**Desktop — cursor as leader:**
Add a fourth force that steers the flock toward the cursor position. Strength depends on distance — stronger when cursor is far (the flock chases), weaker when near (it catches up and relaxes).

```typescript
const dx = cursorX - p.x;
const dy = cursorY - p.y;
const dist = Math.sqrt(dx * dx + dy * dy);
const leaderStrength = Math.min(dist / 300, 1.0) * LEADER_WEIGHT;
p.vx += (dx / dist) * leaderStrength;
p.vy += (dy / dist) * leaderStrength;
```

`LEADER_WEIGHT ≈ 0.12` — strong enough to guide, weak enough that the flock still feels organic.

**Mobile — tilt as directional bias:**
Gyro tilt adds a global directional force to all particles. `gammaNorm` → horizontal push, `betaNorm` → vertical push.

```typescript
p.vx += gyroGx * TILT_FORCE;
p.vy += gyroGy * TILT_FORCE;
```

`TILT_FORCE ≈ 0.08` — subtle but enough to steer the swarm over a few seconds.

### Collision detection

Same pass-through approach as Section C. Loop through all pairs, check overlap. When overlapping:
- Increase both orbs' brightness (proportional to overlap depth)
- Fire `playDyad(freqA, freqB, velocity)` with 600ms cooldown per pair
- No physical separation or velocity changes — boids forces handle all movement

---

## Interaction

### Desktop
- **Cursor leads the flock** — move fast to pull the flock into a chase, move slow to let it catch up and cluster
- **No click/drag interaction** — the flock is autonomous. The cursor is a gentle attractor, not a grab. This keeps the section feeling different from Section C's slingshot mechanic.

### Mobile
- **Tilt steers the flock direction** — same gyro flow as other sections. "Enable Motion" permission prompt.
- **Touch as leader point** — touch position replaces cursor position for leader steering
- Falls back to touch-only if gyro denied

---

## Visuals

### Orb rendering
Same as Section A: flat fill + vibrant stroke + note label. Per-note colors from `NOTE_COLORS` map (Section C's pattern — direct note→color, not via `HARMONIC_COLORS`). Viewport-responsive sizing.

### Direction indicator
Each orb gets a tiny velocity tick mark — a 4px line extending from the orb's edge in its direction of travel. DUN at 12% opacity. This gives the flock a subtle sense of directionality without cluttering the visual.

### Flock density visual
When orbs cluster tightly (average pairwise distance < 80px), the cluster gets a soft halo — a faint circle encompassing the group at 3% opacity DUN. When scattered, no halo. This makes the tight/scattered states visually distinct.

### Collision glow
Same as Section C: overlapping orbs brighten proportionally. Plus a faint line between the colliding pair (same `COLLISION_LINE_DURATION = 200ms`).

### Chord label
Georgia italic, centered, 6% opacity, 16% flash on change. Same as all sections.

### Background
Gunmetal (#1F2627). Same as all sections.

---

## Section Config

```typescript
{
  letter: 'D',
  name: 'Flock',
  hint: '',
  hintMobile: '',
  hintActionMobile: '',
  description:
    'Orbs follow flocking rules — separation, alignment, cohesion — and move as a swarm. Your cursor leads the flock. Tight clusters create dense chords; scattered orbs play sparse, isolated notes.',
  instructions: [
    { icon: 'cursor', text: '<strong>Move your cursor</strong> — the flock follows, chasing or clustering' },
    { icon: 'eye', text: '<strong>Tight flock</strong> = dense harmony · <strong>Scattered</strong> = sparse notes' },
    { icon: 'refresh', text: '<strong>Pick a chord</strong> — orbs retune and the flock reshuffles' },
  ],
  instructionsMobile: [
    { icon: 'move', text: '<strong>Tilt</strong> to steer the flock direction' },
    { icon: 'cursor', text: '<strong>Touch</strong> to attract the swarm toward your finger' },
    { icon: 'eye', text: 'Tight flock = dense harmony, scattered = sparse notes' },
  ],
  controls: ['tempo', 'timeSignature', 'decay', 'reverb'],
}
```

---

## Files Created / Modified

| File | Action | Notes |
|------|--------|-------|
| `components/experiments/CollisionChanges/Flock.tsx` | **Create** | Standalone component — canvas, boids physics loop, chord dropdown, audio hookup |
| `components/experiments/CollisionChanges/CodeChordsSwitch.tsx` | **Edit** | Add `activeSection === 3` → `<Flock />` |
| `data/experiments.ts` | **Edit** | Add 'Flock' to `sections` array (index 3), add section config to `codeChordsSectionConfigs` (index 3) |
| `components/experiments/CollisionChanges/audioEngine.ts` | **No changes** | Reuse mono synth path |
| `components/experiments/CollisionChanges/chordData.ts` | **No changes** | Same progression, same voice leading |
| `components/experiments/CollisionChanges/useChordProgression.ts` | **No changes** | Same jumpToChord API |
| `components/experiments/CollisionChanges/types.ts` | **No changes** | Existing Particle interface has vx/vy which boids use directly |

---

## Acceptance Criteria

1. Tile D appears in pagination bar (A, B, C, D)
2. Seven orbs move as a flock with visible separation/alignment/cohesion behavior
3. Flock clusters when stationary, stretches when chasing cursor/tilt
4. Edge wrapping — orbs exiting one side appear on the opposite side
5. Desktop: cursor acts as flock leader (move to guide the swarm)
6. Mobile: tilt steers flock direction
7. Mobile: touch acts as leader point
8. Pass-through collisions — overlapping orbs glow and trigger `playDyad()` (no physical bounce)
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

---

## Builder Notes

### Key deviations from spec

1. **Hybrid orbital-boids physics, not pure boids.** The spec called for classic boids (separation/alignment/cohesion) with cursor as a passive leader. The builder created a fundamentally different system: one orb is designated the **flock leader** (`isLeader: true`), and the remaining 6 orbs **orbit the leader** using radial spring + tangential force (like mini Gravity Wells around a moving center). Boids separation/alignment/cohesion still run but are secondary to the orbital behavior. The result looks more like a murmuration than a classic boid flock.

2. **Leader wander system.** When no cursor is present (or on mobile without touch), the leader orb autonomously wanders using a smooth wander-circle technique — slowly rotating its heading angle to create graceful bezier-like S-curves. Soft boundary avoidance steers it back when near edges (18% margin). This makes the section visually alive even without user interaction.

3. **Grab-and-drag interaction (not in spec).** The user can click/tap any orb to grab it. The grabbed orb follows the cursor smoothly (lerp 0.25). Other orbs orbit the grabbed orb instead of the leader. This replaces the spec's "cursor as passive leader" — the interaction is direct, not indirect.

4. **Shake detection.** When the grabbed orb is moved fast (velocity > 8px/frame), it triggers audio: `playDyad()` between the grabbed orb and a random partner. Nearby orbs get pushed outward from the shake point. This is a completely new mechanic not in the spec.

5. **Flight trails (150-point history).** Each orb records a smooth trail of its recent path (sampled every 50ms). Trails are rendered as dashed bezier curves in DUN color with fading opacity. NaN break markers handle edge-wrap discontinuities. The spec only called for a 4px direction tick — the builder replaced it with full flight trails.

6. **Breathing modulation.** Boids weights oscillate with a `breathPhase` cosine curve synced to the metronome. On the downbeat: high cohesion + low separation (flock contracts). Between beats: low cohesion + high separation (flock expands). This creates a visible "breathing" rhythm tied to the music.

7. **Per-orb orbit identity.** Each follower orb gets a unique orbit radius (70–195px), speed multiplier, CW/CCW direction (alternating), and eccentricity phase offset (golden angle spacing). This prevents lockstep orbiting and creates visual variety.

8. **Collision cooldown shortened to 300ms** (spec said 600ms). Dense orbital flocking creates more overlaps, so shorter cooldown gives a richer layered sound.

9. **Boids radii much larger than spec.** Separation: 100px (spec: 50), Alignment: 250px (spec: 120), Cohesion: 600px (spec: 200). The large cohesion radius means all orbs always see each other. This makes sense given the orbital model — they're not really a "flock" in the classic sense.

10. **No flock density halo.** The spec called for a soft DUN circle when orbs clustered tightly. Removed — the flight trails already communicate density visually.
