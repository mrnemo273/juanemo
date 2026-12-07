# EXP-02 Section G: Rain — Falling Notes

**Status:** ✅ COMPLETE
**Section letter:** G (seventh and final section in Code Chords)
**Slug:** `code-chords` (same experiment, new section)
**Depends on:** Sections A–F (all ✅ or in progress)

---

## Summary

Notes fall like rain. A continuous emitter spawns orbs at the top of the canvas — they fall under gravity, collide with each other mid-air, and play their note as they exit through the bottom of the frame. No bouncing — orbs pass through and disappear. The density is controllable: drizzle for a ballad, downpour for uptempo chaos. Tilt adds wind. When the chord changes, newly spawned drops carry the new chord's colors and notes — the rain gradually shifts, creating a visible and audible "wave" as new harmony replaces old. Auto-plays on load with the first chord selected.

This is the most ambient section in Code Chords. Where Magnets was about tension and Freeze was about silence, Rain is about flow.

---

## Architecture: Standalone Component

```typescript
// CodeChordsSwitch.tsx
if (activeSection === 6) return <Rain />;
if (activeSection === 5) return <FreezeRelease />;
if (activeSection === 4) return <Magnets />;
if (activeSection === 3) return <Flock />;
if (activeSection === 2) return <GravityWell />;
if (activeSection === 1) return <PianoSplit />;
return <CollisionChanges />;
```

`Rain.tsx` is a standalone component with its own canvas, RAF loop, and particle management. Imports from shared modules.

---

## Builder Realities (from Sections A–F)

| # | Reality | Impact on Rain |
|---|---------|----------------|
| R.1 | **Chords are user-driven only.** `jumpToChord(index)` via dropdown. | Same dropdown. Chord changes don't affect existing falling orbs — only newly spawned ones carry the new chord. |
| R.2 | **Audio starts on first chord pick.** | Auto-selects first chord on audio start — rain begins immediately. No empty canvas state. |
| R.3 | **Custom dropdown.** | Same dropdown. |
| R.4 | **Georgia italic chord label** at 6% opacity, 16% flash. | Same label. |
| R.5 | **Mid-air collisions.** | Elastic bounce collisions between orbs mid-air with 1.4× energy boost. Orbs deflect off each other. `playDyad()` on collision with 600ms cooldown. |
| R.6 | **Pause when settings open.** | Same. |
| R.7 | **Spawn spring animation.** | NOT used. Rain drops spawn at the top edge and fall immediately. No spring-in. The entrance IS the fall. |
| R.8 | **Viewport-responsive orb sizing.** | Yes. Desktop: 15–35px radius. Mobile: 12–26px. Smaller than other sections. |
| R.9 | **No hint text.** Empty strings. | Same. |
| R.10 | **Mono synth path.** | `playNote()` on exit through bottom. `playDyad()` on mid-air collision. |
| R.11 | **Chord strum on selection.** | Same. |
| R.12 | **Metronome.** | Same. |
| R.13 | **HARMONIC_COLORS map.** | Same. New-chord drops vs old-chord drops have different colors — this is the wave effect. |
| R.14 | **No trails.** | Correct. Falling orbs don't leave trails. The visual is the fall path itself. |
| R.15 | **No drag interaction.** | Correct. Rain is observational + density control. No grabbing individual drops. |
| R.16 | **Spring equilibrium (Magnets) not used.** | Correct. Pure gravity. |
| R.17 | **Beat-synced breathing not used.** | Correct. Spawning is continuous, not rhythmic. |
| R.18 | **Collision energy push.** | Elastic bounce with 1.4× boost between orbs mid-air. Approach vs separating logic to prevent orbiting. |
| R.19 | **Freeze toggle not used.** | Correct. Rain has no freeze state. |
| R.20 | **`soundEnabled` in ExperimentControlsContext.** | Respect it. If sound off, splashes and collisions are visual-only. |
| R.21 | **Edge behavior.** | Bottom: orbs pass through and are removed (play note on exit). Sides: horizontal wrapping. Top: spawn point + clamped after collision push. |

---

## Physics: Emitter + Gravity + Pass-Through Bottom

### Spawning

```typescript
const RAIN_SPAWN_Y = -30; // Just above canvas top
const MIN_DENSITY = 3;    // orbs/second (drizzle)
const MAX_DENSITY = 12;   // orbs/second (downpour)
const MAX_PARTICLES = 30; // Hard cap — stop spawning above this

// Spawn timer
let spawnAccumulator = 0;
const spawnInterval = 1000 / currentDensity; // ms between spawns

// Each frame:
spawnAccumulator += dt;
while (spawnAccumulator >= spawnInterval && particles.length < MAX_PARTICLES) {
  spawnAccumulator -= spawnInterval;
  spawnOrb();
}
```

**New orb setup:**
- X position: random across canvas width (with 20px margin from edges)
- Y position: `RAIN_SPAWN_Y` (just above top edge)
- vx: small random horizontal drift `(Math.random() - 0.5) * 0.6`
- vy: initial downward velocity `2 + Math.random() * 2` (2–4 px/frame)
- Note: round-robin through current chord tones (cycle index 0, 1, 2... through `getChordTone(i % chordLength)`)
- bounceCount: 0

### Gravity

```typescript
const RAIN_GRAVITY = 0.05;   // Constant downward acceleration
const WIND_FORCE = 0.04;     // Horizontal force from tilt
const AIR_DAMPING = 0.999;   // Very slight horizontal damping
const MAX_FALL_SPEED = 5;    // Terminal velocity cap

// Per frame:
p.vy += RAIN_GRAVITY * dt;
p.vy = Math.min(p.vy, MAX_FALL_SPEED);
p.vx *= AIR_DAMPING;

// Wind from tilt (mobile) or cursor X (desktop)
p.vx += windForce * dt;
```

### Bottom Exit (No Bounce)

Orbs pass through the bottom edge. When fully off-screen, play a note and remove:

```typescript
const EXIT_FADE_DURATION = 200;

if (p.y - p.radius >= canvasH) {
  // Play exit note
  playRainNote(p.frequency);
  // Mark for immediate removal
  p.fadeStartTime = now - EXIT_FADE_DURATION - 1;
}
```

No bounce, no restitution, no floor physics. Orbs fall in, play notes on collision mid-air, and play their note on the way out.

### Side Edges: Wrapping

```typescript
// Wrap horizontally (rain curtain effect)
if (p.x < -p.radius) p.x = canvasW + p.radius;
if (p.x > canvasW + p.radius) p.x = -p.radius;
```

### Mid-Air Collisions

Elastic bounce collisions between orbs. When two falling orbs overlap:
- Separation + elastic velocity exchange with 1.4× energy boost
- Approach vs separating logic (approach = elastic bounce, separating = gentle push apart)
- `playDyad()` with 600ms cooldown per pair
- Collision flash line (200ms fade)

### Particle Removal

Remove orbs when:
- Center passes below canvas bottom (`p.y - p.radius >= h`) — immediate removal
- Safety net: `ORB_LIFETIME` (4000ms) exceeded from spawn time

---

## Density Control

### Desktop: Mouse Y → Density

```typescript
// Mouse Y position maps to density
// Top of canvas = low density (drizzle), bottom = high density (downpour)
const densityT = cursorY / canvasH; // 0 (top) → 1 (bottom)
const density = MIN_DENSITY + densityT * (MAX_DENSITY - MIN_DENSITY);
```

### Mobile: Gyro Beta → Density, Gamma → Wind

```typescript
// Beta (forward tilt) → density
// Phone level (beta ≈ 0) = drizzle
// Phone tilted forward (beta > 0) = downpour
const betaT = orientation.betaNorm; // 0–1, where 0.5 is level
const density = MIN_DENSITY + Math.max(0, (betaT - 0.3) / 0.7) * (MAX_DENSITY - MIN_DENSITY);
// Density increases only when tilted forward past 30% of range

// Gamma (left-right tilt) → wind
const windForce = (orientation.gammaNorm - 0.5) * 2 * WIND_FORCE;
// -WIND_FORCE (left tilt) to +WIND_FORCE (right tilt)
```

### Desktop: Mouse X → Wind (subtle)

```typescript
const windT = (cursorX / canvasW - 0.5) * 2; // -1 to 1
const windForce = windT * WIND_FORCE * 0.5; // Half strength compared to tilt
```

### Tap/Click → Burst

Tap or click spawns a burst of 5–7 orbs at the tap location (instead of top edge). They scatter slightly outward from the tap point, then fall under gravity. Like poking a puddle.

---

## Chord Change Waves

The signature visual of this section. When the user picks a new chord:

1. Existing falling orbs **keep their old chord's notes and colors**
2. Newly spawned orbs carry the **new chord's notes and colors**
3. Over 2–4 seconds, the old-chord drops land and fade while new-chord drops fill the screen
4. The color shift is gradual — a "wave" of new color washing down from the top

**Implementation:** Each orb stores its `chordIndex` at spawn time. On chord change, update the current chord but DON'T retune existing orbs. Only new spawns get the new chord. Old orbs play their original notes on landing.

This is different from all other sections (which retune existing orbs via voice-leading). The wave effect is Rain's unique identity.

---

## Visuals

### Orb Rendering

- **Smaller than other sections:** radius 15–35px desktop (vs 30–65px in Section A)
- Mobile: 12–26px
- Same flat fill + vibrant stroke + note label (but label may be too small on tiny drops — show label only on orbs with radius ≥ 18px)
- Per-note colors from HARMONIC_COLORS
- **Vertical stretch on fast drops:** when `vy > 3`, apply `scaleY = 1 + (vy - 3) / 10 * 0.2` (max 1.2×). Subtle — makes fast rain feel like rain.

### Splash Effect

On exit through bottom:
- Expanding ring at exit point (bottom edge)
- Color: orb's note color at 15% opacity
- Expands from 0.5× radius to 1.5× radius over 200ms
- Fades from 15% → 0% opacity over same duration
- Puddle mark added at exit position

```typescript
interface Splash {
  x: number;
  y: number;
  color: string;
  startTime: number;
  startRadius: number;
  endRadius: number;
}

// Render splash:
const age = Date.now() - splash.startTime;
const t = age / 200; // 0–1
if (t >= 1) { remove splash; continue; }
const radius = splash.startRadius + (splash.endRadius - splash.startRadius) * t;
const alpha = 0.15 * (1 - t);
ctx.beginPath();
ctx.arc(splash.x, splash.y, radius, 0, Math.PI * 2);
ctx.strokeStyle = /* splash.color with alpha */;
ctx.lineWidth = 1;
ctx.stroke();
```

### Puddle Accumulation (Bottom Edge)

A faint color record of where drops have landed:
- On each first-bounce: draw a 1px tall rectangle at the landing X position (width = orb diameter)
- Color: note color at 2% opacity
- These persist for the duration of the section (not cleared each frame)
- Use an offscreen canvas or imageData buffer to accumulate without overdraw

**Implementation note:** The puddle can be a separate canvas layered behind the main canvas, or a persistent imageData that's drawn once per frame under everything else. The offscreen approach is cleaner — render puddle marks to an offscreen canvas, then `drawImage()` it onto the main canvas each frame before orbs.

### Exit Removal

Orbs are removed immediately when their center passes below the canvas bottom — no visible fade on screen. The exit is clean: orb falls off the bottom edge and is gone.

### Background

Gunmetal (#1F2627). No dim, no overlay. Clean.

### Chord Label

Georgia italic, centered, 6% → 16% flash on change. Standard.

---

## Audio Behavior

| Event | Sound |
|-------|-------|
| Exit through bottom | `playNote(p.frequency)` — single note on the way out |
| Mid-air collision | `playDyad(a.frequency, b.frequency)` — elastic bounce collision sound |
| Chord change | `playChordStrum()` — standard strum |

**Audio density management:** At max density (12/s), exit events could overwhelm. Global `lastPlayNoteTime` with 50ms minimum gap between ANY note plays creates natural gaps even during downpours. Collision dyads have separate 600ms per-pair cooldown.

```typescript
const MIN_NOTE_GAP = 50; // ms between any two playNote calls
let lastNoteTime = 0;

function playRainNote(note: string) {
  const now = Date.now();
  if (now - lastNoteTime < MIN_NOTE_GAP) return;
  lastNoteTime = now;
  playNote(note);
}
```

---

## Mobile-First Enhancements (from Playbook)

| Pattern | Implementation |
|---------|---------------|
| **P1: Tilt-as-Physics** | Beta → density, gamma → wind direction. Core mechanic. |
| **P6: Haptic Rhythm** | Subtle 10ms tick on each first-bounce landing. Feels like raindrops tapping your hand. |
| **P7: Orientation-Mode-Switch** | Landscape mode: rain falls sideways (gravity rotated 90°). Wind comes from tilt in the other axis. Like turning a rain window on its side. OPTIONAL — only if it's easy. |

---

## Section Config

```typescript
{
  letter: 'G',
  name: 'Rain',
  hint: '',
  hintMobile: '',
  hintActionMobile: '',
  description:
    'Notes fall like rain. Each drop sounds on landing. Control the density — drizzle for a ballad, downpour for uptempo. Chord changes color the falling waves.',
  instructions: [
    { icon: 'move-v', text: '<strong>Mouse Y</strong> controls rain density (top = drizzle, bottom = downpour)' },
    { icon: 'cursor', text: '<strong>Mouse X</strong> adds subtle wind direction' },
    { icon: 'refresh', text: '<strong>Chord changes</strong> color new drops — watch the wave shift down' },
  ],
  instructionsMobile: [
    { icon: 'move', text: '<strong>Tilt forward</strong> for heavy rain, level for drizzle' },
    { icon: 'move', text: '<strong>Tilt sideways</strong> for wind direction' },
    { icon: 'click', text: '<strong>Tap</strong> for a burst of drops' },
  ],
  controls: ['tempo', 'timeSignature', 'decay', 'reverb'],
}
```

---

## Files Created / Modified

| File | Action | Notes |
|------|--------|-------|
| `components/experiments/CollisionChanges/Rain.tsx` | **Create** | Standalone component — canvas, emitter, gravity, splash, puddle |
| `components/experiments/CollisionChanges/CodeChordsSwitch.tsx` | **Edit** | Add `activeSection === 6` → `<Rain />` |
| `data/experiments.ts` | **Edit** | Add 'Rain' to `sections` array (index 6), add section config |
| All other files | **No changes** | |

---

## Acceptance Criteria

| # | Criterion | Status |
|---|-----------|--------|
| RA.1 | Tile G appears in pagination bar (A–G) | ✅ |
| RA.2 | Orbs spawn continuously from top edge — auto-plays on load | ✅ |
| RA.3 | Spawn density controlled by mouse Y (desktop) / beta tilt (mobile): 3–12 orbs/sec | ✅ |
| RA.4 | Wind direction controlled by mouse X (desktop) / gamma tilt (mobile) | ✅ |
| RA.5 | Orbs fall under constant gravity with terminal velocity cap | ✅ |
| RA.6 | Orb plays `playNote()` on exit through bottom with 50ms global gap | ✅ |
| RA.7 | Puddle mark at exit point (2% opacity, persists on offscreen canvas) | ✅ |
| RA.8 | Orbs pass through bottom and are removed immediately (no bouncing) | ✅ |
| RA.9 | Maximum 30 active particles — spawning pauses at cap | ✅ |
| RA.10 | Mid-air collisions: elastic bounce with 1.4× energy boost + `playDyad()` with 600ms cooldown | ✅ |
| RA.11 | Chord change: existing orbs keep old notes/colors, new spawns carry new chord | ✅ |
| RA.12 | Visible color wave effect as new-chord drops replace old-chord drops | ✅ |
| RA.13 | Tap/click spawns burst of 5–7 orbs at tap location | ✅ |
| RA.14 | Side edges: horizontal wrapping (rain curtain) | ✅ |
| RA.15 | Smaller orbs than other sections (15–35px desktop, 12–26px mobile) | ✅ |
| RA.16 | Note label hidden on orbs with radius < 18px | ✅ |
| RA.17 | Vertical stretch on fast-falling orbs (subtle, max 1.2× scaleY) | ✅ |
| RA.18 | Mobile: haptic tick (10ms) on exit (Android) | ✅ |
| RA.19 | Respects `soundEnabled` from ExperimentControlsContext | ✅ |
| RA.20 | Custom chord dropdown, Georgia italic label, metronome all present | ✅ |
| RA.21 | Pause when settings open (emitter stops, physics pauses) | ✅ |
| RA.22 | Section transition works to/from G | ✅ |
| RA.23 | Sections A–F still work identically | ✅ |

---

## Builder Notes

*(To be filled in by the builder after implementation.)*

### Deviations

| # | Spec Said | Builder Did | Why |
|---|-----------|-------------|-----|
| D.1 | Bottom bounce with 3-bounce lifetime | No bounce — orbs pass through bottom and are removed | Bouncing caused persistent pile-up at floor. Pass-through is cleaner and more rain-like. |
| D.2 | Pass-through mid-air collisions | Elastic bounce collisions with 1.4× energy boost | More dynamic — orbs deflect off each other creating interesting trajectories. |
| D.3 | Audio starts on first chord pick | Auto-selects first chord on audio start | More immediate — rain starts as soon as user interacts. |
| D.4 | 1–15 orbs/sec, max 40 particles | 3–12 orbs/sec, max 30 particles | Tuned for visual balance with smaller orbs. |
| D.5 | 100ms note gap | 50ms note gap | Faster gap allows more collision notes to be heard with many small orbs. |
| D.6 | Splash ring on landing | Splash ring on exit + puddle mark | Adapted to pass-through model. |

### Known Issues

- None

---

## Changelog

| Date | Entry |
|------|-------|
| 2026-03-21 | Initial spec. 21 builder realities, 27 acceptance criteria. Emitter + gravity + splash + puddle + chord wave. |
| 2026-03-22 | Implementation complete. Major deviation: no bounce — orbs pass through bottom. Elastic mid-air collisions. Auto-play. Tuned to 15–35px orbs, 30 max particles, 3–12/sec density. |
