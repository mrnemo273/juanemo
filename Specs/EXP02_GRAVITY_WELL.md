# EXP-02 Section C: Gravity Well — Orbital Physics

**Status:** 🔲 TODO
**Section letter:** C (third section in Code Chords)
**Slug:** `code-chords` (same experiment, new section)
**Depends on:** Section A (Collision Changes ✅), Section B (Piano Split ✅), Deep Linking (in progress)

---

## Summary

Orbs orbit a central mass like planets, each carrying a note from the active chord. Inner orbits are faster (Kepler's law), outer orbits are slower. Collisions happen when orbits cross — triggering the same audio engine as Section A. The user can slingshot orbs into new orbits on desktop, or tilt to warp the orbit center on mobile.

This is the first section to use a fundamentally different physics model from Section A's free-float. It reuses the same chord progression, audio engine, per-note color palette, and visual language.

---

## Architecture: How It Fits

### Current pattern (from Section B)

`CodeChordsSwitch.tsx` currently renders components by `activeSection` index:
```typescript
if (activeSection === 1) return <PianoSplit />;
return <CollisionChanges />;
```

Section C follows this same pattern — a new standalone component:
```typescript
if (activeSection === 2) return <GravityWell />;
if (activeSection === 1) return <PianoSplit />;
return <CollisionChanges />;
```

### Why a standalone component (not a mode flag)

The omnibus spec (`EXP02_SECTIONS_BF.md`) originally proposed refactoring `useParticlePhysics` with a `PhysicsMode` enum. The builder for Section B went a different direction — `PianoSplit.tsx` is a fully independent component with its own physics loop, particle arrays, and render cycle. This was the right call: each section's physics are different enough that sharing a hook would create a tangle of conditionals.

**Gravity Well follows the PianoSplit pattern:** a standalone `GravityWell.tsx` component with its own canvas, physics loop, and particle management. It imports from the shared modules (`audioEngine.ts`, `chordData.ts`, `useChordProgression.ts`, `types.ts`) but owns its orbital physics.

---

## Builder Reality (from Sections A & B)

These are deviations from the original omnibus spec that the builders of Sections A and B established. Section C must follow these patterns:

| # | Reality | Impact |
|---|---------|--------|
| R.1 | **Chords are user-driven only** — no auto-advancing timer. User picks chords from a dropdown. `useChordProgression.jumpToChord(index)` sets the active chord. | Gravity Well needs the same custom dropdown UI as Sections A & B. |
| R.2 | **Audio starts on first chord pick**, not on mount. `handleAudioStart()` → `initAudio()` → `startMetronome()`. | No sound until user interacts with the chord dropdown. |
| R.3 | **Custom dropdown** (bone/cream overlay, not native `<select>`). CSS classes in `CollisionChanges.module.css`. | Reuse the same dropdown styles. |
| R.4 | **Georgia italic chord label** on canvas at 6% opacity, 16% flash on chord change (200ms). | Same canvas-rendered chord label. |
| R.5 | **Edge bounce audio** — `playNote(frequency, velocity)` fires when orbs bounce off canvas edges. `edgeBouncesRef` pattern on the physics API. | Gravity Well needs edge bounce audio on the orbital boundary (canvas edges). |
| R.6 | **Pause when settings open** — `controlsRef.current.paused` skips physics step. ExperimentFrame sets `paused: panelOpen`. | Same pause guard in the RAF loop. |
| R.7 | **Spawn spring animation** — `spawnScale = 1 - 0.7 * exp(-6t) * cos(t * π * 2.5)` over 250ms. New orbs bounce into existence. | Same spawn animation for newly placed orbs. |
| R.8 | **Viewport-responsive orb sizing** — `setOrbSizes(viewportWidth)` scales between 320–3840px. | Call `setOrbSizes()` on mount and resize. |
| R.9 | **ExperimentFrame is position: fixed** — top/bottom bars at z-index 30, settings panel at z-index 25 with scrim overlay. The experiment canvas fills the space between fixed bars via `.viewportWrap`. | Canvas sizing accounts for the frame bars. |
| R.10 | **Chord strum on selection** — `playChordStrum()` fires arpeggiated notes (70ms stagger, low-to-high) when user picks a chord. | Same strum behavior on chord dropdown pick. |
| R.11 | **Metronome** — NoiseSynth + bandpass 4kHz, Tone.Transport with swing 0.66. Starts on first chord pick. Tempo/time-signature from controls context. | Same metronome. Use `startMetronome()`, `setMetronomeTempo()`, `setMetronomeTimeSignature()`. |

---

## Physics: Orbital Motion

### Core mechanic

Each orb has an `angle`, `orbitRadius`, and `angularVelocity`. Position is computed from these:

```typescript
particle.angle += particle.angularVelocity * dt;
particle.x = centerX + particle.orbitRadius * Math.cos(particle.angle);
particle.y = centerY + particle.orbitRadius * Math.sin(particle.angle);
```

### Kepler's law (simplified)

Inner orbits are faster: `angularVelocity = K / Math.sqrt(orbitRadius³)` where K is a tuning constant. This means chord tones (inner) cross paths with extensions (outer) at regular intervals, creating rhythmic collision patterns.

### Orbit assignment

On chord change (via `voiceLeadAssignment`), orbs retune and get orbit radii based on their musical role:

| Role | Orb count | Orbit radius | Angular velocity |
|------|-----------|-------------|-----------------|
| Root | 1 | 60–70px | Fastest |
| 3rd | 1 | 80–90px | Fast |
| 5th | 1 | 100–110px | Medium |
| 7th | 1 | 120–130px | Medium-slow |
| 9th | 1 | 145–155px | Slow |
| Octave root | 1 | 165–175px | Slowest |
| Extra 5th | 1 | 135–145px | Medium-slow |

Seven orbs total — same count as Section A. Each gets a unique orbit radius with slight randomization (±5px) to prevent perfect lockstep.

### Orbit transitions on chord change

When the chord changes and orbs retune, their orbit radii smoothly transition to their new assignments over 500ms (same LERP_DURATION as Section A's frequency lerp). The orb spirals inward or outward during the transition.

```typescript
// During transition:
particle.orbitRadius += (particle.targetOrbitRadius - particle.orbitRadius) * 0.05;
// Recalculate angular velocity for new radius:
particle.angularVelocity = K / Math.pow(particle.orbitRadius, 1.5);
```

### Collision detection

Same circle-circle detection as Section A. When two orbs' positions overlap (distance < sum of radii), fire a collision event. Same `playDyad()` call, same 600ms cooldown per pair. After collision, both orbs get a small radial kick (±5px/s) that decays back to their stable orbit over ~1s.

### Canvas edge bounces

Orbs whose orbit carries them outside the canvas bounds bounce off the edge (same as Section A). Edge bounce triggers `playNote(frequency, velocity)`. This happens naturally when the orbit center is offset (via tilt) and large orbits clip the viewport edge.

---

## Interaction

### Desktop

**Slingshot (click-drag):**
- Click an orb to grab it (orb stops orbiting, follows cursor)
- Drag to build a velocity vector (show a faint direction line while dragging)
- On release: the drag vector magnitude maps to a new orbit radius
  - Short flick → stays near current orbit
  - Long drag → flings to outer orbit (or inner if dragged inward)
- The orb transitions to the new orbit radius over 300ms
- Same cursor attractor logic as Section A for non-dragged orbs (gentle pull toward cursor)

**Cursor attractor:**
- When not dragging, cursor position applies a gentle pull on all orbs (CURSOR_G = 0.15, ATTRACTION_RADIUS = 400px) — same as Section A
- This subtly warps orbits near the cursor without breaking the overall orbital pattern

### Mobile

**Tilt offsets orbit center:**
- `gammaNorm` → center X offset (±80px from screen center)
- `betaNorm` → center Y offset (±60px from screen center)
- This warps circular orbits into visually elliptical paths — orbs still orbit the shifted center, but relative to the viewport they trace ellipses
- Effect: tilting creates asymmetric crossing patterns, which changes the collision rhythm

**Touch attractor:**
- Touch position acts as cursor attractor (same as Section A mobile behavior)
- No slingshot on mobile (too fiddly) — the tilt interaction is the primary mobile mechanic

**Gyro permission:**
- Same "Enable Motion" flow as Sections A and B
- Falls back to touch-only if denied

---

## Visuals

### Orb rendering
Same as Section A: flat fill + vibrant stroke + note label. Per-note colors from `HARMONIC_COLORS`. Viewport-responsive sizing via `setOrbSizes()`.

### Orbit ring guides
Faint circles at each assigned orbit radius. Color: DUN (#D6C5AB) at 3% opacity. 1px stroke. These rings update when orbits change on chord change (transition with the orbs).

### Central mass
Subtle radial glow at the orbit center point. DUN at 5% opacity, 60px radius gradient (solid center fading to transparent). If the center is offset by tilt, the glow moves with it.

### Slingshot direction line (desktop only)
While dragging an orb, render a thin line from the orb to the cursor. DUN at 10% opacity, 1px. Disappears on release.

### Chord label
Same as Section A: Georgia italic at 6% opacity, centered on canvas. Flashes to 16% on chord change (200ms).

### Background
Same gunmetal (#1F2627) as all Code Chords sections.

---

## Section Config

```typescript
{
  letter: 'C',
  name: 'Gravity Well',
  hint: 'Drag orbs to fling them into new orbits',
  hintMobile: 'Tilt to warp the orbits',
  hintActionMobile: 'Enable Motion',
  description:
    'Orbs orbit a central mass — inner orbits carry chord tones, outer orbits carry extensions. Inner orbits are faster, so crossing points create rhythmic collisions. Drag an orb to slingshot it to a new orbit.',
  instructions: [
    { icon: 'cursor', text: '<strong>Drag an orb</strong> to slingshot it to a new orbit radius' },
    { icon: 'eye', text: '<strong>Inner orbits</strong> are faster — chord tones orbit close to the center' },
    { icon: 'refresh', text: '<strong>Pick a chord</strong> — orbs retune and spiral to new orbits' },
  ],
  instructionsMobile: [
    { icon: 'move', text: '<strong>Tilt</strong> to offset the orbit center (creates elliptical paths)' },
    { icon: 'cursor', text: '<strong>Touch</strong> to gently attract nearby orbs' },
    { icon: 'eye', text: 'Chord tones orbit close, extensions orbit far' },
  ],
  controls: ['tempo', 'timeSignature', 'decay', 'reverb'],
}
```

---

## Files Created / Modified

| File | Action | Notes |
|------|--------|-------|
| `components/experiments/CollisionChanges/GravityWell.tsx` | **Create** | Standalone component — canvas, orbital physics loop, chord dropdown, audio hookup |
| `components/experiments/CollisionChanges/CodeChordsSwitch.tsx` | **Edit** | Add `activeSection === 2` → `<GravityWell />` |
| `data/experiments.ts` | **Edit** | Add 'Gravity Well' to `sections` array, add section config to `codeChordsSectionConfigs` |
| `components/experiments/CollisionChanges/types.ts` | **Edit** | Add optional orbital fields to Particle: `orbitRadius`, `angularVelocity`, `angle`, `targetOrbitRadius` |
| `components/experiments/CollisionChanges/CollisionChanges.module.css` | **Minor edit** | Orbit ring guide styles if needed (or handle via canvas) |
| `components/experiments/CollisionChanges/audioEngine.ts` | **No changes** | Reuse existing mono synth + metronome |
| `components/experiments/CollisionChanges/chordData.ts` | **No changes** | Same progression, same voice leading |
| `components/experiments/CollisionChanges/useChordProgression.ts` | **No changes** | Same jumpToChord API |

---

## Acceptance Criteria

1. Section C tile appears in bottom bar pagination (A, B, C)
2. Clicking tile C loads Gravity Well with orbital motion visible
3. Seven orbs orbit a central point — inner orbits visibly faster than outer
4. Collision audio fires when orbits cross (same dyads as Section A)
5. Custom chord dropdown works — picking a chord retunes orbs and spirals them to new radii
6. Chord strum plays on chord selection (arpeggiated, 70ms stagger)
7. Georgia italic chord label at 6% opacity, 16% flash on change
8. Desktop: click-drag an orb to slingshot it to a new orbit radius
9. Desktop: cursor gently attracts nearby orbs
10. Mobile: tilt offsets the orbit center, creating elliptical paths
11. Mobile: touch attracts nearby orbs
12. Faint orbit ring guides visible at each radius (DUN, 3% opacity)
13. Subtle central glow at orbit center (DUN, 5% opacity)
14. Edge bounce audio when orbits clip the canvas boundary
15. Metronome starts on first chord pick
16. Pause when settings panel opens
17. Spawn spring animation on initial orb placement
18. Viewport-responsive orb sizing via setOrbSizes()
19. Section transition (fadeOut → loader → fadeIn) plays when switching to/from C
20. Deep link `/experiments/code-chords#C` loads Section C directly
21. `npm run build` — zero errors
22. 60fps on desktop and mobile

---

## Builder Notes

### Key deviations from spec

1. **Pass-through collisions, not physical bounces.** The original spec called for circle-circle collision with separation and radial kicks (±5px). In practice this caused severe jitter — the collision separation fought the orbital positioning, snapping orbs back to their orbit the next frame. The fix: orbs pass through each other freely. When they overlap, both glow brighter (proportional to overlap depth) and the audio dyad fires with the same 600ms cooldown. No physical separation, no radial kicks. This feels much more natural for orbital motion.

2. **No edge bounce logic.** The spec called for edge bounces with `playNote()` when orbits clip the canvas boundary. On mobile, outer orbits routinely extend past the viewport. The edge bounce angle reflection (`Math.PI - angle`) broke orbital paths and caused orbs to get stuck. Removed entirely — orbs now orbit freely off-screen and come back around naturally on their circular path.

3. **No central glow.** Removed the radial gradient at the orbit center per user feedback — cleaner without it.

4. **No hint text.** Set `hint`, `hintMobile`, and `hintActionMobile` to empty strings in the section config, matching Sections A and B. The dropdown is self-explanatory.

5. **Mobile-specific orbit radii.** Desktop uses radii from 80–360px. Mobile uses tighter radii (55–255px) so orbs cross paths more frequently on the smaller viewport. Orbs also have a 28px minimum radius floor on mobile (vs 20px desktop) for better visibility and more collisions.

6. **KEPLER_K tuned to 30.** The spec suggested 800 as a tuning constant. At 800, inner orbs completed nearly a quarter turn per frame. K=30 gives inner orbits ~1.8s per revolution and outer orbits ~8s — feels natural and musical.

7. **Dashed orbit ring guides.** The spec called for solid 1px rings. Changed to dashed (6px dash, 4px gap) per user feedback — gives a nicer solar system aesthetic.

8. **Slingshot clamp range 80–360px.** Matches the wider desktop orbit radii (spec originally had 50–180px).
