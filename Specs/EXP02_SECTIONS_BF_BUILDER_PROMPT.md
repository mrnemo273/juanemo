# EXP-02 Sections B–F — Builder Prompt

## Your Mission

You are expanding Experiment 02 (Code Chords) from one section to six. Section A (free-float collisions) is live. You're adding five new sections — each uses the same Tone.js audio engine and chord progression but applies a different physics model to the orbs. The pagination tiles should show A–F, section transitions use the spinning arrow loader, and the chord progression keeps ticking across section switches.

## Required Reading (Do This First)

1. **Read `Specs/EXP02_SECTIONS_BF.md`** — end to end. Full spec with physics math, interaction models, section configs, and acceptance criteria. Single source of truth.

2. **Read `Specs/EXP02_COLLISION_CHANGES.md`** — the original spec + builder notes. Contains the live physics tuning values, audio config, and known issues you need to be aware of.

3. **Read `components/experiments/CollisionChanges/CollisionChanges.tsx`** — main component. You're adding section switching and mode-based rendering here.

4. **Read `components/experiments/CollisionChanges/useParticlePhysics.ts`** — physics hook. You're extending this with 5 new step functions (orbit, flock, magnets, freezeRelease, rain).

5. **Read `components/experiments/CollisionChanges/chordData.ts`** — you're adding `noteToMidi()` and `CONSONANCE_TABLE` here for the Magnets section.

6. **Read `components/ExperimentFrame.tsx`** — understand how it handles multi-section experiments: pagination tiles, `activeSection` context, section transition loader (3-phase: fade-out → spinner → fade-in). Generative Typography (Experiment 01) is the reference for how a 6-section experiment integrates.

7. **Read `data/experiments.ts`** — you're updating the Code Chords entry with 6 sections and 6 sectionConfigs.

## The Five New Sections

### B — Gravity Well
Orbs orbit a central mass. Inner orbits (chord tones) are faster, outer orbits (extensions) are slower — Kepler's law. Drag to slingshot orbs to new orbits. Tilt offsets the center, warping orbits into ellipses. Collisions happen when orbits cross.

**Key physics:** `angle += angularVelocity * dt`, `x = centerX + radius * cos(angle)`. Angular velocity = K / sqrt(r³).

### C — Flock
Boids algorithm: separation + alignment + cohesion. Cursor/tilt leads the flock. Tight flock = dense chords, scattered = sparse notes. Edge wrapping instead of bouncing. The density of the flock IS the musical texture.

**Key physics:** Three steering forces per particle per frame. Speed limit. Leader attraction toward cursor/tilt.

### D — Magnets
Consonant intervals attract, dissonant intervals repel. Force based on a consonance table (unison = 12, tritone = 0). The big moment: chord changes reshuffle relationships. A tritone in G7 resolves to a major 3rd in Cmaj7 — two repelling orbs suddenly snap together.

**Key physics:** `noteToMidi()` → compute semitone interval → look up consonance → attraction or repulsion force.

### E — Freeze & Release
Tap to freeze all motion (silence). Tap to release (burst of collisions). Longer freeze = bigger burst (velocity multiplier scales with duration). Tilt while frozen aims the burst direction. Chord progression keeps running during silence.

**Key physics:** Boolean `frozen` flag. Stored velocities. Burst factor = 1.5 + min(duration/3000, 1.0).

### F — Rain
Continuous emitter: orbs spawn at top, fall under gravity, sound on bottom-hit, fade after 3 bounces. Density controlled by mouse Y (desktop) or beta tilt (mobile). Gamma tilt = wind. Chord changes color new drops — visible wave transition.

**Key physics:** Spawn rate (1–15/s), downward gravity (0.08), low restitution (0.4), 3-bounce lifetime, max 40 particles.

## What You're Modifying

### useParticlePhysics.ts (Major)
Add a `mode` parameter. Extract current logic into `stepFreeFloat()`. Add: `stepOrbit()`, `stepFlock()`, `stepMagnets()`, `stepRain()`. Freeze/release is handled in the main component (just stop calling `step()` when frozen). All modes share collision detection.

### CollisionChanges.tsx (Major)
Read `activeSection` from context. Map to physics mode. On section change: reset particles, reinit with new mode. Add freeze toggle (Section E). Add rain emitter loop (Section F). Canvas rendering stays mostly the same — add orbit guides (B), flock direction ticks (C), attraction/repulsion lines (D), frozen glow (E), splash/puddle (F).

### chordData.ts (Minor)
Add `noteToMidi(noteName: string): number` and `CONSONANCE_TABLE: number[]` (12 entries, indexed by semitone interval).

### types.ts (Minor)
Add `PhysicsMode` type. Add optional fields to Particle: `orbitRadius`, `angularVelocity`, `angle`, `targetOrbitRadius`, `bounceCount`, `spawnTime`.

### data/experiments.ts (Edit)
Update sections array to 6 entries. Update sectionConfigs to 6 entries. Fix Section A letter from `'1'` to `'A'`.

## ⚠️ What You Must NOT Break

1. **Section A behavior** — free-float collisions, cursor gravity, tap to spawn. Identical to current.
2. **Audio engine** — do not modify audioEngine.ts. Just call `playDyad()` from new sections.
3. **Chord progression** — do not modify useChordProgression.ts. It keeps running across section switches.
4. **Experiment 01** (Generative Typography) — completely untouched.
5. **Section transition loader** — the 3-phase fade/spinner/fade must work between all 6 sections.
6. **ExperimentFrame** — no modifications. It reads sections/sectionConfigs from the data.

## Section Switching Strategy

When `activeSection` changes:
1. Clear the particle array
2. Set the new physics mode
3. Call `initParticles()` with the current chord's notes (NOT the first chord — the progression has been running)
4. Reset any section-specific state (frozen flag, rain emitter, etc.)
5. Do NOT reinit audio. Do NOT reset the chord timer.

## Physics Tuning Starting Points

| Section | Key Parameter | Start Value |
|---------|--------------|-------------|
| B Orbit | Kepler K constant | 800 |
| B Orbit | Inner radius | 60–100px |
| B Orbit | Outer radius | 120–180px |
| C Flock | Separation radius | 30px |
| C Flock | Alignment radius | 80px |
| C Flock | Cohesion radius | 120px |
| C Flock | Max speed | 3.0 |
| D Magnets | Magnet G constant | 0.04 |
| E Freeze | Min burst factor | 1.5x |
| E Freeze | Max burst factor | 2.5x |
| F Rain | Gravity | 0.08 |
| F Rain | Restitution | 0.4 |
| F Rain | Max particles | 40 |
| F Rain | Orb radius | 12–25px |

These are starting points. Tune by feel — the goal is each section should feel distinctly different from Section A while being musically interesting.

## Acceptance Criteria

1. Six pagination tiles (A–F) in the bottom bar
2. Section transition loader works between all sections
3. Each section has visibly distinct physics
4. Collision audio works in all sections
5. Chord progression is continuous across section switches
6. Section B: orbital motion, slingshot, tilt warps orbits
7. Section C: flock contracts/scatters, cursor/tilt leads
8. Section D: consonance attracts, dissonance repels, chord change reshuffles
9. Section E: freeze/release toggle, burst scales with duration
10. Section F: rain falls, density controllable, splash on landing
11. Mobile gyro works per-section
12. Settings panel correct per-section
13. 60fps across all sections
14. `npm run build` — zero errors
15. Experiment 01 unaffected

## When You're Done

Add your builder notes to `Specs/EXP02_SECTIONS_BF.md`. Document physics tuning values per section, section switching approach, performance notes, and known issues.
