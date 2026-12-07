# EXP-02 Section F: Freeze & Release — Builder Prompt

**Read first:** `Specs/EXP02_FREEZE_RELEASE.md` (full spec with 30 acceptance criteria)
**Reference:** `Specs/MOBILE_FIRST_PLAYBOOK.md` (patterns P1, P6, P10)

---

## What You're Building

A new standalone section for the Code Chords experiment. Tap/click to freeze all orbs — silence, stillness, tension. Tap/click again to release — burst, cascade, sound. The longer the freeze, the bigger the burst.

This is the simplest section physics-wise (free-float from Section A) but the most dramatic interaction-wise. One toggle. One question: "when do I let go?"

---

## Existing Architecture

### Files You'll Create
- `components/experiments/CollisionChanges/FreezeRelease.tsx` — standalone component

### Files You'll Modify
- `components/experiments/CollisionChanges/CodeChordsSwitch.tsx` — add `activeSection === 5` dispatch
- `data/experiments.ts` — add section name + config at index 5

### Files You'll Read (Reference)
- `components/experiments/CollisionChanges/CollisionChanges.tsx` — Section A free-float physics (your base)
- `components/experiments/CollisionChanges/Magnets.tsx` — collision energy push pattern, edge bounce pattern
- `components/experiments/CollisionChanges/audioEngine.ts` — `initAudio`, `playDyad`, `playChordStrum`, metronome functions
- `components/experiments/CollisionChanges/useChordProgression.ts` — `jumpToChord`, `PROGRESSION`, `getChordTone`
- `components/experiments/CollisionChanges/chordData.ts` — `HARMONIC_COLORS`
- `components/experiments/CollisionChanges/types.ts` — `Particle`, `CollisionEvent`, `ChordTone`
- `lib/ExperimentControlsContext.tsx` — now includes `soundEnabled: boolean`

### Switch Pattern
```typescript
// CodeChordsSwitch.tsx — add this at the top of the chain
if (activeSection === 5) return <FreezeRelease />;
if (activeSection === 4) return <Magnets />;
if (activeSection === 3) return <Flock />;
// ...etc
```

---

## Core State Machine

The section has exactly two states:

```
UNFROZEN (default)
  ├─ Physics: free-float (Section A behavior)
  ├─ Audio: active (collisions trigger dyads, metronome audible)
  ├─ Visuals: standard orb rendering
  │
  │  [click / tap / Space]
  │
  ▼
FROZEN
  ├─ Physics: positions locked, velocities stored
  ├─ Audio: suppressed (metronome tracks time silently)
  ├─ Visuals: crystalline orbs, dimmed background, "FROZEN" label + timer
  ├─ Chord dropdown: still works (label updates, no strum audio)
  ├─ Mobile tilt: stored as burst aim vector (not applied to positions)
  │
  │  [click / tap / Space]
  │
  ▼
RELEASE → immediately transitions back to UNFROZEN
  ├─ Burst: velocities × burstFactor (1.5–2.5× based on freeze duration)
  ├─ Random scatter added to prevent parallel paths
  ├─ Mobile: stored tilt vector applied as velocity offset
  ├─ Burst trails: 6-position trails for 600ms
  ├─ Canvas flash: white 8%, 200ms fade
  ├─ Collision cascade: staggered dyads from the scatter
  ├─ Haptic burst: navigator.vibrate([30, 20, 50, 20, 80]) on Android
```

---

## Step 1: Scaffold FreezeRelease.tsx

Start from Section A's CollisionChanges.tsx structure. You need:
- Canvas + RAF loop
- 7 particles with free-float physics
- Chord dropdown + chord label
- Audio hookup (initAudio, playDyad, metronome)
- Cursor/tilt gravity
- Pass-through collision detection

Copy these patterns from CollisionChanges.tsx (Section A) — it's the closest ancestor.

Then add the freeze toggle:

```typescript
const frozenRef = useRef(false);
const freezeStartRef = useRef(0);
const storedTiltRef = useRef({ x: 0, y: 0 });
const burstTrailsRef = useRef<Map<number, { points: {x:number,y:number}[], startTime: number }>>(new Map());

function toggleFreeze() {
  if (frozenRef.current) {
    // RELEASE
    release();
  } else {
    // FREEZE
    frozenRef.current = true;
    freezeStartRef.current = Date.now();
    storedTiltRef.current = { x: 0, y: 0 };
  }
}
```

---

## Step 2: Freeze Logic

In the RAF loop, guard the physics step:

```typescript
if (frozenRef.current) {
  // Don't update positions or detect collisions
  // But DO update stored tilt vector from gyro
  if (orientation.isAvailable || orientation.permissionState === 'not-required') {
    storedTiltRef.current = {
      x: (orientation.gammaNorm - 0.5) * 2, // -1 to 1
      y: (orientation.betaNorm - 0.5) * 2,  // -1 to 1
    };
  }
  // Still render (crystalline effect, shimmer, timer)
  renderFrozen(ctx, particles, Date.now() - freezeStartRef.current);
  return; // Skip physics
}

// Normal free-float physics step...
```

### Metronome during freeze

Don't stop the metronome — just mute it. The simplest approach:

```typescript
// On freeze:
// If audioEngine exposes a metronome gain node, ramp to -Infinity
// Otherwise, use a flag to skip metronome click playback

// On release:
// Unmute metronome gain
```

If the audioEngine doesn't expose a metronome mute function, add a `muteMetronome()` / `unmuteMetronome()` pair, OR simply track freeze state and skip the `playNote` call inside the metronome callback. Check how the metronome is implemented in audioEngine.ts and pick the cleanest approach.

### Chord changes during freeze

The chord dropdown must still work during freeze:

```typescript
const handleChordChange = (index: number) => {
  jumpToChord(index);

  if (!frozenRef.current) {
    // Normal: play strum, retune orbs with lerp
    if (soundEnabled) playChordStrum(/* ... */);
  } else {
    // Frozen: retune orbs (update target notes) but NO strum audio
    // Orbs don't visually move (positions frozen) — only their note assignments change
    // The visual label updates, hinting at what's coming on release
  }
};
```

---

## Step 3: Release Logic

```typescript
function release() {
  const frozenDuration = Date.now() - freezeStartRef.current;
  const burstFactor = 1.5 + Math.min(frozenDuration / 3000, 1.0) * 1.0;

  const particles = particlesRef.current;
  for (const p of particles) {
    // Amplify stored velocities
    p.vx *= burstFactor;
    p.vy *= burstFactor;

    // Add tilt-aimed offset (mobile)
    p.vx += storedTiltRef.current.x * burstFactor * 0.5;
    p.vy += storedTiltRef.current.y * burstFactor * 0.5;

    // Random scatter prevents parallel paths
    p.vx += (Math.random() - 0.5) * burstFactor * 0.3;
    p.vy += (Math.random() - 0.5) * burstFactor * 0.3;

    // Initialize burst trail for this orb
    burstTrailsRef.current.set(p.id, {
      points: [{ x: p.x, y: p.y }],
      startTime: Date.now(),
    });
  }

  // Visual flash
  canvasFlashRef.current = Date.now();

  // Haptic burst (Android only)
  if ('vibrate' in navigator) {
    navigator.vibrate([30, 20, 50, 20, 80]);
  }

  // Unfreeze
  frozenRef.current = false;

  // Unmute metronome
  // unmuteMetronome();
}
```

---

## Step 4: Frozen Visuals

### Crystalline orb rendering

```typescript
function renderFrozen(ctx: CanvasRenderingContext2D, particles: Particle[], elapsed: number) {
  const w = ctx.canvas.width;
  const h = ctx.canvas.height;

  // Background + dim overlay
  ctx.fillStyle = BACKGROUND;
  ctx.fillRect(0, 0, w, h);
  ctx.fillStyle = 'rgba(0, 0, 0, 0.03)';
  ctx.fillRect(0, 0, w, h);

  for (const p of particles) {
    const shimmer = 1 + 0.05 * Math.sin(elapsed * 0.006 * Math.PI * 2 * 3); // 3Hz shimmer
    const color = HARMONIC_COLORS[p.note] || '#D6C5AB';

    // Orb fill with shimmer
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.displayRadius * p.spawnScale, 0, Math.PI * 2);
    ctx.fillStyle = color;
    ctx.globalAlpha = 0.25 * shimmer;
    ctx.fill();

    // Brighter stroke (0.9 instead of 0.6)
    ctx.strokeStyle = color;
    ctx.globalAlpha = 0.9;
    ctx.lineWidth = 2;
    ctx.stroke();

    // Note label
    ctx.globalAlpha = 0.7;
    ctx.fillStyle = '#E8DED1';
    ctx.font = `${Math.round(p.displayRadius * 0.45)}px Georgia`;
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText(p.note.replace(/\d/, ''), p.x, p.y);

    ctx.globalAlpha = 1;

    // Optional: frost lines (4 radial lines, 20px, DUN at 5%)
    const frostAlpha = 0.05;
    ctx.strokeStyle = `rgba(214, 197, 171, ${frostAlpha})`;
    ctx.lineWidth = 0.5;
    for (let i = 0; i < 4; i++) {
      const angle = (i / 4) * Math.PI * 2 + elapsed * 0.0002; // Slowly rotate
      const r = p.displayRadius * p.spawnScale;
      ctx.beginPath();
      ctx.moveTo(p.x + Math.cos(angle) * r, p.y + Math.sin(angle) * r);
      ctx.lineTo(p.x + Math.cos(angle) * (r + 20), p.y + Math.sin(angle) * (r + 20));
      ctx.stroke();
    }
  }

  // "FROZEN" label + timer
  const seconds = (elapsed / 1000).toFixed(1);
  ctx.textAlign = 'center';
  ctx.textBaseline = 'bottom';
  ctx.font = '500 10px "DM Sans", sans-serif';
  ctx.letterSpacing = '0.2em';
  ctx.fillStyle = 'rgba(214, 197, 171, 0.3)';

  const fadeIn = Math.min(elapsed / 300, 1); // 300ms fade in
  ctx.globalAlpha = fadeIn;
  ctx.fillText('FROZEN', w / 2, h - 60);

  ctx.font = '300 14px "DM Sans", sans-serif';
  ctx.fillStyle = 'rgba(214, 197, 171, 0.25)';
  ctx.fillText(`${seconds}s`, w / 2, h - 42);
  ctx.globalAlpha = 1;
}
```

**Note:** `ctx.letterSpacing` has limited browser support. If it doesn't work, manually kern or skip the letter-spacing. Not critical.

---

## Step 5: Release Burst Trails

Burst trails are SHORT-LIVED — only during the scatter after release. Not permanent.

```typescript
const BURST_TRAIL_DURATION = 600; // ms
const BURST_TRAIL_FADE = 200;    // additional fade after recording stops
const BURST_TRAIL_POSITIONS = 6;
const BURST_TRAIL_SAMPLE_INTERVAL = 40; // ms between samples

// In RAF loop (unfrozen), after position update:
const now = Date.now();
for (const p of particles) {
  const trail = burstTrailsRef.current.get(p.id);
  if (!trail) continue;

  const trailAge = now - trail.startTime;

  if (trailAge < BURST_TRAIL_DURATION) {
    // Still recording
    trail.points.push({ x: p.x, y: p.y });
    if (trail.points.length > BURST_TRAIL_POSITIONS) trail.points.shift();
  } else if (trailAge < BURST_TRAIL_DURATION + BURST_TRAIL_FADE) {
    // Fading out — no new points, just render at decreasing alpha
  } else {
    // Done — remove trail
    burstTrailsRef.current.delete(p.id);
  }
}

// Render trails:
for (const [id, trail] of burstTrailsRef.current) {
  const trailAge = now - trail.startTime;
  const fadeAlpha = trailAge > BURST_TRAIL_DURATION
    ? 1 - (trailAge - BURST_TRAIL_DURATION) / BURST_TRAIL_FADE
    : 1;

  ctx.strokeStyle = `rgba(214, 197, 171, ${0.15 * fadeAlpha})`;
  ctx.lineWidth = 1;
  ctx.setLineDash([6, 8]);
  ctx.beginPath();
  trail.points.forEach((pt, i) => {
    if (i === 0) ctx.moveTo(pt.x, pt.y);
    else ctx.lineTo(pt.x, pt.y);
  });
  ctx.stroke();
  ctx.setLineDash([]);
}
```

---

## Step 6: Input Handlers

### Canvas click/tap

```typescript
const handleCanvasInteraction = useCallback((e: React.MouseEvent | React.TouchEvent) => {
  e.preventDefault();

  // First interaction: init audio if needed
  if (!audioStartedRef.current) {
    handleAudioStart();
    return; // First tap starts audio, doesn't freeze
  }

  toggleFreeze();
}, []);
```

Attach to `onMouseDown` and `onTouchStart` on the canvas.

### Space bar (desktop)

```typescript
useEffect(() => {
  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.code === 'Space' && !e.repeat) {
      e.preventDefault();
      if (audioStartedRef.current) {
        toggleFreeze();
      }
    }
  };
  window.addEventListener('keydown', handleKeyDown);
  return () => window.removeEventListener('keydown', handleKeyDown);
}, []);
```

---

## Step 7: Edge Bounce + Collision Energy Push

Carry forward from Magnets:

```typescript
// Edge bounce (not wrapping)
if (p.x < p.radius) { p.x = p.radius; p.vx *= -0.5; }
if (p.x > canvasW - p.radius) { p.x = canvasW - p.radius; p.vx *= -0.5; }
if (p.y < p.radius) { p.y = p.radius; p.vy *= -0.5; }
if (p.y > canvasH - p.radius) { p.y = canvasH - p.radius; p.vy *= -0.5; }

// Collision energy push (on collision, push nearby orbs outward)
const COLLISION_PUSH = 1.5;
function applyCollisionPush(source: Particle, all: Particle[]) {
  for (const other of all) {
    if (other === source) continue;
    const dx = other.x - source.x;
    const dy = other.y - source.y;
    const dist = Math.sqrt(dx * dx + dy * dy);
    if (dist < 250 && dist > 0) {
      const strength = COLLISION_PUSH * (1 - dist / 250);
      other.vx += (dx / dist) * strength;
      other.vy += (dy / dist) * strength;
    }
  }
}
```

---

## Step 8: Canvas Flash on Release

```typescript
const canvasFlashRef = useRef(0); // timestamp of last flash

// In render loop:
if (canvasFlashRef.current > 0) {
  const flashAge = Date.now() - canvasFlashRef.current;
  if (flashAge < 200) {
    const flashAlpha = 0.08 * (1 - flashAge / 200);
    ctx.fillStyle = `rgba(255, 255, 255, ${flashAlpha})`;
    ctx.fillRect(0, 0, w, h);
  } else {
    canvasFlashRef.current = 0;
  }
}
```

---

## Step 9: Section Config + Data

Add to `data/experiments.ts`:

**In `sections` array** (index 5):
```typescript
sections: ['Collision Changes', 'Piano Split', 'Gravity Well', 'Flock', 'Magnets', 'Freeze & Release'],
```

**In `codeChordsSectionConfigs`** (index 5):
```typescript
{
  letter: 'F',
  name: 'Freeze & Release',
  hint: '',
  hintMobile: '',
  hintActionMobile: '',
  description: 'Silence is music too. Freeze all motion — orbs hang in space, no sound. Release and they burst outward. The longer the silence, the bigger the burst.',
  instructions: [
    { icon: 'click', text: '<strong>Click anywhere</strong> or press <strong>Space</strong> to toggle freeze' },
    { icon: 'eye', text: '<strong>Longer freeze</strong> = more dramatic release burst' },
    { icon: 'refresh', text: '<strong>Change chords</strong> while frozen — the harmony shifts under the silence' },
  ],
  instructionsMobile: [
    { icon: 'click', text: '<strong>Tap anywhere</strong> to freeze and release' },
    { icon: 'move', text: '<strong>Tilt while frozen</strong> to aim the burst direction' },
    { icon: 'clock', text: 'Hold the silence — watch the timer build' },
  ],
  controls: ['tempo', 'timeSignature', 'decay', 'reverb'],
},
```

---

## Build Order

| Step | Task |
|------|------|
| 1 | Scaffold `FreezeRelease.tsx` from CollisionChanges.tsx (Section A) structure |
| 2 | Implement freeze toggle (state machine, position lock, velocity store) |
| 3 | Implement release burst (burst factor, scatter, tilt aim) |
| 4 | Frozen visuals (crystalline orbs, shimmer, dim, frost lines, label+timer) |
| 5 | Release visuals (canvas flash, burst trails, elevated collision lines) |
| 6 | Audio behavior (metronome mute/unmute, suppress strum during freeze, collision cascade on release) |
| 7 | Input handlers (click, tap, Space bar) |
| 8 | Edge bounce + collision energy push |
| 9 | Haptic burst on release (Android) |
| 10 | Wire CodeChordsSwitch + experiments.ts |
| 11 | Test: freeze 0s, 1s, 3s, 5s — verify burst scales. Test chord change during freeze. Test tilt aim on mobile. |
| 12 | `npm run build` — zero errors |

---

## What NOT to Do

1. **No drag interaction.** The ONLY interaction is freeze/release toggle. Simplicity is the entire point. No dragging, no pinning, no multi-touch.
2. **No spring forces / magnetic forces.** This is free-float (Section A physics). No rest distances, no tangent orbiting, no `SPRING_K`.
3. **No permanent trails.** Burst trails last 600ms + 200ms fade. Then they're gone.
4. **No breathing modulation.** No cosine-wave weight oscillation. The rhythm here is human — you decide when to freeze and release.
5. **Don't stop the Tone.js Transport during freeze.** The metronome needs to stay in sync. Mute its output, don't stop the clock.
6. **Don't play chord strum during freeze.** Chord changes while frozen are silent. The strum would break the tension.
7. **Don't make the frozen state too complex.** The shimmer + dim + label/timer is enough. If frost lines look bad, cut them. If the chord-change force-line flash feels forced, skip it. Less is more for this section.
8. **No flight trails from Flock.** The 150-point bezier system is overkill. Burst trails are simple arrays of 6 points.
9. **Don't ignore `soundEnabled`.** Check `controlsRef.current.soundEnabled` before any audio calls.

---

## Acceptance Criteria

See `Specs/EXP02_FREEZE_RELEASE.md` — **30 criteria** (FR.1–FR.30).

---

## Builder Notes Section

*(To be filled in by the builder after implementation.)*

### Deviations

| # | Spec Said | Builder Did | Why |
|---|-----------|-------------|-----|
| | | | |

### Known Issues

-
