# EXP-02 Section G: Rain — Builder Prompt

**Read first:** `Specs/EXP02_RAIN.md` (full spec with 27 acceptance criteria)

---

## What You're Building

The final section of Code Chords. Notes fall like rain from the top of the canvas. They splash on landing (play a note), bounce a few times, and fade away. Density is controllable — drizzle to downpour. When the chord changes, NEW drops carry the new chord's colors while old drops keep falling with old colors, creating a visible wave of color change washing down the screen.

This is an emitter-based particle system, not the fixed-7-orb model of other sections. Orbs are born, fall, splash, bounce, die. Max 40 alive at once.

---

## Existing Architecture

### Files You'll Create
- `components/experiments/CollisionChanges/Rain.tsx` — standalone component

### Files You'll Modify
- `components/experiments/CollisionChanges/CodeChordsSwitch.tsx` — add `activeSection === 6`
- `data/experiments.ts` — add section name + config at index 6

### Reference Files
- `components/experiments/CollisionChanges/CollisionChanges.tsx` — canvas/RAF patterns
- `components/experiments/CollisionChanges/Magnets.tsx` — edge bounce, viewport-responsive sizing
- `components/experiments/CollisionChanges/audioEngine.ts` — `playNote`, `playDyad`, `playChordStrum`, metronome
- `components/experiments/CollisionChanges/useChordProgression.ts` — `getChordTone`, `PROGRESSION`
- `components/experiments/CollisionChanges/chordData.ts` — `HARMONIC_COLORS`
- `lib/ExperimentControlsContext.tsx` — includes `soundEnabled: boolean`

---

## Key Difference from Other Sections

Other sections spawn exactly 7 orbs (one per chord tone) and retune them on chord change. Rain is fundamentally different:

- **Continuous spawning** — new orbs created every frame (rate = density setting)
- **No retuning** — existing orbs keep their notes forever
- **Chord change = color wave** — only NEW spawns carry new chord. Old drops keep old colors.
- **Orbs die** — after 3 bounces + 400ms fade, orbs are removed from the array
- **Max 40** — hard cap, stop spawning above this

This means the particle array is dynamic (push/splice), not fixed-length.

---

## Step 1: Scaffold Rain.tsx

Start from CollisionChanges.tsx but strip out the fixed particle initialization. You need:
- Canvas + RAF loop
- Chord dropdown + chord label + metronome
- Audio hookup
- Gyro hook (for tilt → density + wind)
- Cursor tracking (for mouse Y → density, mouse X → wind)

Replace the static 7-orb init with an emitter system.

### Rain Particle Extension

```typescript
interface RainParticle extends Particle {
  bounceCount: number;
  fadeStartTime: number | null;
  chordIndex: number; // which chord this drop belongs to (for wave effect)
}
```

---

## Step 2: Emitter System

```typescript
const MIN_DENSITY = 1;     // orbs/sec
const MAX_DENSITY = 15;    // orbs/sec
const MAX_PARTICLES = 40;
const SPAWN_Y = -30;       // above canvas top

const spawnAccRef = useRef(0);
const noteIndexRef = useRef(0); // round-robin through chord tones

function spawnOrb(x?: number, y?: number) {
  const chord = currentChordRef.current;
  const tones = chord.notes; // array of ChordTone
  const tone = tones[noteIndexRef.current % tones.length];
  noteIndexRef.current++;

  const isMobile = viewportRef.current <= MOBILE_BREAKPOINT;
  const radius = isMobile
    ? 10 + Math.random() * 8    // 10–18px mobile
    : 12 + Math.random() * 13;  // 12–25px desktop

  const particle: RainParticle = {
    id: nextId++,
    x: x ?? (20 + Math.random() * (canvasW - 40)),
    y: y ?? SPAWN_Y,
    vx: (Math.random() - 0.5) * 0.6,
    vy: 2 + Math.random() * 2,
    radius,
    displayRadius: radius,
    note: tone.note,
    color: HARMONIC_COLORS[tone.note] || '#D6C5AB',
    spawnScale: 1,
    bounceCount: 0,
    fadeStartTime: null,
    chordIndex: currentChordIndexRef.current,
  };
  particlesRef.current.push(particle);
}

// In RAF loop:
const density = computeDensity(); // from mouse Y or gyro beta
const spawnInterval = 1000 / density;
spawnAccRef.current += dtMs;

while (spawnAccRef.current >= spawnInterval && particlesRef.current.length < MAX_PARTICLES) {
  spawnAccRef.current -= spawnInterval;
  spawnOrb();
}
```

---

## Step 3: Gravity + Wind + Bottom Bounce

```typescript
const RAIN_GRAVITY = 0.08;
const WIND_FORCE = 0.04;
const AIR_DAMPING = 0.999;
const MAX_FALL_SPEED = 6;
const RAIN_RESTITUTION = 0.35;
const MAX_BOUNCES = 3;
const SPLASH_FADE_DURATION = 400;

for (const p of particles) {
  if (p.fadeStartTime && Date.now() - p.fadeStartTime > SPLASH_FADE_DURATION) {
    // Mark for removal
    continue;
  }

  // Gravity
  p.vy += RAIN_GRAVITY * dt;
  p.vy = Math.min(p.vy, MAX_FALL_SPEED);
  p.vx += windForce * dt;
  p.vx *= AIR_DAMPING;

  p.x += p.vx * dt;
  p.y += p.vy * dt;

  // Bottom bounce
  if (p.y + p.radius >= canvasH) {
    p.y = canvasH - p.radius;
    p.vy *= -RAIN_RESTITUTION;
    p.bounceCount++;

    if (p.bounceCount === 1) {
      // Splash!
      playRainNote(p.note);
      splashesRef.current.push({
        x: p.x, y: canvasH,
        color: p.color,
        startTime: Date.now(),
        startRadius: p.radius,
        endRadius: p.radius * 2,
      });
      // Haptic
      if ('vibrate' in navigator) navigator.vibrate(10);
      // Puddle mark
      addPuddleMark(p.x, p.radius * 2, p.color);
    }

    if (p.bounceCount >= MAX_BOUNCES) {
      p.fadeStartTime = Date.now();
    }
  }

  // Side wrapping
  if (p.x < -p.radius) p.x = canvasW + p.radius;
  if (p.x > canvasW + p.radius) p.x = -p.radius;
}

// Remove dead particles
particlesRef.current = particlesRef.current.filter(p =>
  !(p.fadeStartTime && Date.now() - p.fadeStartTime > SPLASH_FADE_DURATION)
);
```

---

## Step 4: Density Control

### Desktop
```typescript
function computeDensity(): number {
  if (isMobile) {
    // Beta tilt → density
    const betaT = orientation.betaNorm; // 0–1
    return MIN_DENSITY + Math.max(0, (betaT - 0.3) / 0.7) * (MAX_DENSITY - MIN_DENSITY);
  } else {
    // Mouse Y → density
    const t = cursorY / canvasH;
    return MIN_DENSITY + t * (MAX_DENSITY - MIN_DENSITY);
  }
}

function computeWind(): number {
  if (isMobile) {
    return (orientation.gammaNorm - 0.5) * 2 * WIND_FORCE;
  } else {
    return ((cursorX / canvasW) - 0.5) * 2 * WIND_FORCE * 0.5;
  }
}
```

---

## Step 5: Splash Effect

```typescript
interface Splash {
  x: number;
  y: number;
  color: string;
  startTime: number;
  startRadius: number;
  endRadius: number;
}

// Render splashes
for (const splash of splashesRef.current) {
  const age = Date.now() - splash.startTime;
  const t = age / 200;
  if (t >= 1) continue; // remove later

  const radius = splash.startRadius + (splash.endRadius - splash.startRadius) * t;
  const alpha = 0.15 * (1 - t);

  ctx.beginPath();
  ctx.arc(splash.x, splash.y, radius, 0, Math.PI * 2);
  ctx.strokeStyle = splash.color; // Apply alpha via globalAlpha
  ctx.globalAlpha = alpha;
  ctx.lineWidth = 1;
  ctx.stroke();
  ctx.globalAlpha = 1;
}

// Clean up expired splashes
splashesRef.current = splashesRef.current.filter(s => Date.now() - s.startTime < 200);
```

---

## Step 6: Puddle Accumulation

Use an offscreen canvas:

```typescript
const puddleCanvasRef = useRef<HTMLCanvasElement | null>(null);

// On mount:
const puddleCanvas = document.createElement('canvas');
puddleCanvas.width = canvasW;
puddleCanvas.height = canvasH;
puddleCanvasRef.current = puddleCanvas;

function addPuddleMark(x: number, width: number, color: string) {
  const pCtx = puddleCanvasRef.current?.getContext('2d');
  if (!pCtx) return;
  pCtx.fillStyle = color;
  pCtx.globalAlpha = 0.02;
  pCtx.fillRect(x - width / 2, pCtx.canvas.height - 2, width, 2);
  pCtx.globalAlpha = 1;
}

// In main render, before orbs:
if (puddleCanvasRef.current) {
  ctx.drawImage(puddleCanvasRef.current, 0, 0);
}
```

**Resize handling:** When canvas resizes, recreate the puddle canvas at new dimensions (puddle history is lost — acceptable).

---

## Step 7: Chord Change Wave

```typescript
const handleChordChange = (index: number) => {
  jumpToChord(index);
  currentChordIndexRef.current = index;
  noteIndexRef.current = 0; // Reset round-robin for new chord

  // DON'T retune existing particles
  // New spawns will naturally carry the new chord's notes + colors
  // The wave effect happens organically

  if (soundEnabled) playChordStrum(/* ... */);
};
```

That's it. The wave effect is automatic — old drops keep old colors, new drops have new colors. Over 2–4 seconds the screen transitions.

---

## Step 8: Tap/Click Burst

```typescript
function handleCanvasTap(x: number, y: number) {
  if (!audioStartedRef.current) {
    handleAudioStart();
    return;
  }

  // Spawn burst of 5–7 orbs at tap location
  const burstCount = 5 + Math.floor(Math.random() * 3);
  for (let i = 0; i < burstCount; i++) {
    const angle = Math.random() * Math.PI * 2;
    const speed = 1 + Math.random() * 2;
    const ox = x + Math.cos(angle) * 15;
    const oy = y + Math.sin(angle) * 15;
    spawnOrb(ox, oy);
    // Give burst orbs slight outward velocity
    const p = particlesRef.current[particlesRef.current.length - 1];
    p.vx = Math.cos(angle) * speed;
    p.vy = Math.sin(angle) * speed + 1; // Still biased downward
  }
}
```

---

## Step 9: Orb Rendering

```typescript
for (const p of particles) {
  let alpha = 1;
  if (p.fadeStartTime) {
    const fadeT = (Date.now() - p.fadeStartTime) / SPLASH_FADE_DURATION;
    alpha = 1 - Math.min(fadeT, 1);
  }

  ctx.save();
  ctx.globalAlpha = alpha;

  // Vertical stretch for fast drops
  const stretch = p.vy > 3 ? 1 + (p.vy - 3) / 10 * 0.2 : 1;
  if (stretch > 1) {
    ctx.translate(p.x, p.y);
    ctx.scale(1, Math.min(stretch, 1.2));
    ctx.translate(-p.x, -p.y);
  }

  // Fill
  ctx.beginPath();
  ctx.arc(p.x, p.y, p.displayRadius, 0, Math.PI * 2);
  ctx.fillStyle = p.color;
  ctx.globalAlpha = 0.25 * alpha;
  ctx.fill();

  // Stroke
  ctx.strokeStyle = p.color;
  ctx.globalAlpha = 0.6 * alpha;
  ctx.lineWidth = 1.5;
  ctx.stroke();

  // Label (only if radius >= 18px)
  if (p.displayRadius >= 18) {
    ctx.globalAlpha = 0.6 * alpha;
    ctx.fillStyle = '#E8DED1';
    ctx.font = `${Math.round(p.displayRadius * 0.45)}px Georgia`;
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText(p.note.replace(/\d/, ''), p.x, p.y);
  }

  ctx.restore();
}
```

---

## Step 10: Audio Density Limiter

```typescript
const MIN_NOTE_GAP = 100; // ms
const lastNoteTimeRef = useRef(0);

function playRainNote(note: string) {
  if (!controlsRef.current.soundEnabled) return;
  const now = Date.now();
  if (now - lastNoteTimeRef.current < MIN_NOTE_GAP) return;
  lastNoteTimeRef.current = now;
  playNote(note);
}
```

---

## Build Order

| Step | Task |
|------|------|
| 1 | Scaffold Rain.tsx — canvas, RAF, chord dropdown, audio init |
| 2 | Emitter system — continuous spawning, density parameter |
| 3 | Gravity + wind + bottom bounce + side wrapping |
| 4 | Density control — mouse Y / gyro beta, wind from mouse X / gamma |
| 5 | Splash effect — expanding ring on first landing |
| 6 | Puddle accumulation — offscreen canvas marks |
| 7 | Chord change wave — don't retune, let colors shift naturally |
| 8 | Tap/click burst — spawn 5–7 at tap point |
| 9 | Fade-out on 3rd bounce, particle cleanup |
| 10 | Audio density limiter (100ms gap) |
| 11 | Haptic tick on landing (Android) |
| 12 | Wire CodeChordsSwitch + experiments.ts |
| 13 | Test: drizzle, medium, downpour. Test chord wave. Test 40-particle cap. |
| 14 | `npm run build` — zero errors |

---

## What NOT to Do

1. **No fixed 7-orb initialization.** This is an emitter. Orbs are born and die continuously.
2. **No retuning existing orbs on chord change.** Old drops keep old notes. The wave effect IS the feature.
3. **No spawn spring animation.** The fall IS the entrance.
4. **No trails.** Rain doesn't leave trails — the splash and puddle are the visual record.
5. **No drag interaction.** No grabbing individual drops. Density + wind are the only controls.
6. **No spring forces / magnetic forces / orbital forces.** Pure gravity + wind.
7. **No breathing modulation.** Spawning is continuous, not rhythmic.
8. **No collision energy push.** Drops are independent.
9. **Don't forget the 100ms note gap.** Without it, downpour = audio hell.
10. **Don't forget `soundEnabled`.** All audio calls must check it.

---

## Acceptance Criteria

See `Specs/EXP02_RAIN.md` — **27 criteria** (RA.1–RA.27).

---

## Builder Notes

*(To be filled in by builder.)*

### Deviations

| # | Spec Said | Builder Did | Why |
|---|-----------|-------------|-----|
| | | | |
