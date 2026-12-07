# EXP-01 Generative Typography Upgrade — Builder Prompt

**Read first:** `Specs/EXP01_UPGRADE.md` (full spec with acceptance criteria)
**Reference:** `Specs/MOBILE_FIRST_PLAYBOOK.md` (interaction pattern definitions)

---

## What You're Building

You are adding **ambient sound** and **enhanced mobile interactions** to an existing experiment. The experiment is already built and working — 6 sections of generative variable font typography inside a single component. You are NOT restructuring the component. You are adding capabilities.

**The philosophy:** Each letter in the wordmark has three variable font axes (weight, width, optical size) that already animate visually. You are making those axis changes *audible* — each letter gets a quiet voice that drifts with its axes. The ensemble creates an ambient soundscape. Think Brian Eno, not jazz. No beat, no chords, no rhythm. Just slowly shifting tones.

---

## Existing Architecture (Do Not Change)

### Files You'll Modify
- `components/experiments/GenerativeType.tsx` — 609 lines, 6 inline section functions + main export
- `components/experiments/GenerativeType.module.css` — 213 lines, section styles + keyframes

### Files You'll Create
- `lib/typographyAudio.ts` — new audio engine for EXP-01

### Files You'll Read (Reference Only)
- `lib/generativeAxes.ts` — axis ranges, `randomAxes()`, `randomAxesForWord()`, `axisString()`
- `lib/useDeviceOrientation.ts` — gyro hook with permission flow (beta/gamma normalized 0–1)
- `lib/ExperimentControlsContext.tsx` — `speed`, `easing`, `shuffleKey`, `replayKey`, `activeSection`, `paused`
- `components/experiments/CollisionChanges/audioEngine.ts` — EXP-02's Tone.js patterns (reference for init/dispose)

### Component Structure
```
GenerativeType.tsx
├── Constants: LETTERS='JUANEMO', MOBILE_BREAKPOINT=600
├── Helpers: isMobileViewport(), isTouchDevice()
├── SectionDrift()        — A: per-letter random axis animation on timer loop
├── SectionProximity()    — B: ambient drift + cursor/tilt/touch proximity pull
├── SectionMouseAxes()    — C: X→width, Y→weight direct mapping
├── SectionPerCharHover() — D: CSS :hover on desktop, touch sweep on mobile
├── SectionExpandEntrance() — E: one-shot CSS expand animation + replay
├── SectionBreathing()    — F: CSS breathe keyframe, 4s cycle
└── GenerativeType()      — main export, SECTIONS[activeSection] switch
```

### Key Patterns Already Established
- **Controls via context:** `useContext(ExperimentControlsContext)` → `controls.speed`, `controls.shuffleKey`, etc.
- **controlsRef pattern:** `const controlsRef = useRef(controls); controlsRef.current = controls;` — allows RAF loops to read latest controls without re-triggering effects.
- **Interaction modes:** `InteractionMode = 'mouse' | 'touch' | 'gyro'` — detected on mount, doesn't change.
- **Gyro hook:** `useDeviceOrientation()` returns `{ gammaNorm, betaNorm, permissionState, requestPermission }`.
- **Mobile detection:** `isMobileViewport()` checks `window.innerWidth <= 600`.
- **Section configs:** In `data/experiments.ts`, each section declares its `controls: string[]` array. Only listed controls render in the UI.

---

## Step 1: Create `lib/typographyAudio.ts`

This is the audio engine. It manages per-letter voices and a shared master chain.

### Architecture

```
Per-letter voice (7 total, one per letter in "JUANEMO"):
  Tone.Oscillator(sine/triangle) → Tone.Filter(lowpass) → Tone.Gain → Tone.Panner → masterGain

Master chain:
  masterGain → Tone.Reverb(decay: 4, wet: 0.4) → Tone.Compressor(-20, 4) → Tone.getDestination()
```

### Axis-to-Audio Mapping Functions

```typescript
// Weight → Frequency (logarithmic, inverted: heavy = low)
function wghtToFreq(wght: number): number {
  // wght range: 300–900 → freq range: 400–80 Hz (inverted)
  const t = (wght - 300) / 600; // 0 (light) → 1 (heavy)
  return 400 * Math.pow(80 / 400, t); // 400Hz → 80Hz logarithmic
}

// Width → Filter cutoff (linear: wide = bright)
function wdthToCutoff(wdth: number): number {
  // wdth range: 25–151 → cutoff range: 200–4000 Hz
  const t = (wdth - 25) / 126;
  return 200 + t * 3800;
}

// Optical size → Reverb send (inverted: small opsz = more reverb = distant)
function opszToReverbMix(opsz: number): number {
  // opsz range: 8–144 → reverb wet: 0.8–0.1 (inverted)
  const t = (opsz - 8) / 136;
  return 0.8 - t * 0.7;
}

// Letter index → Stereo pan
function indexToPan(index: number, total: number): number {
  // 0 → -1.0 (left), total-1 → +1.0 (right)
  if (total <= 1) return 0;
  return -1 + (2 * index) / (total - 1);
}
```

### Exports

```typescript
export async function initTypographyAudio(letterCount: number): Promise<void>
// Creates voices. Must be called from a user gesture (click/tap handler).
// Sets master volume to -Infinity (muted). Caller unmutes when ready.

export function updateLetterVoice(index: number, axes: { wght: number; wdth: number; opsz: number }): void
// Called from RAF loop or transition callback. Updates frequency, filter, reverb for one letter.
// Use Tone.js signal ramping: .rampTo(value, 0.3) for smooth transitions.

export function setVoiceBoost(index: number, boost: boolean): void
// +6 dB when boost=true, back to -30 dB when false. For proximity/hover highlighting.

export function setMasterVolume(db: number): void
// Crossfade master. Use for mute toggle and section transitions.

export function setWaveform(type: 'sine' | 'triangle'): void
// Switch all oscillators. For ambient-reactive mode (dark = triangle, light = sine).

export function dispose(): void
// Dispose ALL Tone.js nodes. Call on unmount.

export function isReady(): boolean
// True after initTypographyAudio() completes.
```

### Critical: Audio Lifecycle

```
Mount → nothing (audio not created yet)
First user tap/click anywhere → initTypographyAudio(7) → voices created, master muted
User toggles "Sound" on → setMasterVolume(-12) → audio fades in
Section change → voices keep running, just update axes from new section's values
User toggles "Sound" off → setMasterVolume(-Infinity)
Unmount → dispose()
```

---

## Step 2: Sound Toggle UI

Add a local `soundEnabled` state in the main `GenerativeType()` component (NOT in ExperimentControlsContext — this is EXP-01 specific).

```typescript
const [soundEnabled, setSoundEnabled] = useState(false);
const [audioInitialized, setAudioInitialized] = useState(false);

const handleSoundToggle = useCallback(async () => {
  if (!audioInitialized) {
    await initTypographyAudio(LETTERS.length);
    setAudioInitialized(true);
  }
  const next = !soundEnabled;
  setSoundEnabled(next);
  setMasterVolume(next ? -12 : -Infinity);
}, [soundEnabled, audioInitialized]);
```

**Render:** A small button in the top-right area of the experiment viewport (inside the experiment content area, NOT in the ExperimentFrame controls). Style it minimal — just the word "Sound" with an on/off state. Use existing DUN color for text, BITTERSWEET for the active indicator.

```css
.soundToggle {
  position: absolute;
  top: 12px;
  right: 12px;
  z-index: 10;
  font-family: 'DM Sans', sans-serif;
  font-size: 11px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--color-dun);
  background: none;
  border: 1px solid var(--color-dun);
  border-radius: 2px;
  padding: 4px 10px;
  cursor: pointer;
  opacity: 0.6;
  transition: opacity 0.3s, border-color 0.3s;
}
.soundToggleActive {
  opacity: 1;
  border-color: var(--color-bittersweet);
  color: var(--color-bittersweet);
}
```

Pass `soundEnabled` and `audioInitialized` down to section functions via a ref or by wrapping them in an object ref that sections can read.

---

## Step 3: Wire Audio to Section A (Drift)

Section A already has a timer loop that calls `randomAxesForWord()` and sets inline styles. After each axis update, also call `updateLetterVoice()`:

```typescript
// Inside SectionDrift's animation loop, after setting inline font-variation-settings:
if (audioRef.current) {
  chars.forEach((_, i) => {
    const axes = currentAxes[i]; // the AxisValues just applied
    updateLetterVoice(i, axes);
  });
}
```

On shuffle (`shuffleKey` change): all voices glide to new values naturally because `updateLetterVoice` uses `.rampTo()` with 0.3s transition. The 2s hold period means voices sustain between shifts. This should sound like slowly shifting clusters.

---

## Step 4: Wire Audio to Section F (Breathing) + Fix Speed Control

### Fix Speed Control
The CSS animation `breathe 4s` is hardcoded. Replace with a CSS custom property:

**In GenerativeType.module.css:**
```css
.breatheWord {
  /* ... existing styles ... */
  animation: breathe var(--breathe-duration, 4s) ease-in-out infinite;
}
```

**In SectionBreathing():**
```typescript
function SectionBreathing() {
  const controls = useContext(ExperimentControlsContext);
  const containerRef = useRef<HTMLDivElement>(null);

  // Map speed (1–10 range from controls) to animation duration
  // Speed 1 = 8s (slow), Speed 5 = 4s (default), Speed 10 = 1.5s (fast)
  const duration = useMemo(() => {
    const t = (controls.speed - 1) / 9; // 0–1
    return 8 - t * 6.5; // 8s → 1.5s
  }, [controls.speed]);

  useEffect(() => {
    if (containerRef.current) {
      containerRef.current.style.setProperty('--breathe-duration', `${duration}s`);
    }
  }, [duration]);

  // Audio: sync a single shared voice to the breathing cycle
  // Use a RAF loop that reads the current animation progress
  // and maps it to axis values matching the keyframe
  useEffect(() => {
    if (!audioRef.current) return;
    const startTime = performance.now();
    let raf: number;

    const loop = () => {
      const elapsed = (performance.now() - startTime) / 1000;
      const durationSec = /* read current --breathe-duration */;
      const progress = (elapsed % durationSec) / durationSec; // 0–1 within cycle

      // Keyframe: 0% = max axes, 50% = min axes, 100% = max axes
      // Use cosine curve: cos(progress * 2π) maps 0→1, 0.5→-1, 1→1
      const breathT = (1 + Math.cos(progress * 2 * Math.PI)) / 2; // 1 at 0%, 0 at 50%

      const axes = {
        wght: 300 + breathT * 600,  // 300–900
        wdth: 100 + breathT * 51,   // 100–151
        opsz: 80 + breathT * 64,    // 80–144
      };

      // Update all voices identically (unison breathing)
      for (let i = 0; i < LETTERS.length; i++) {
        updateLetterVoice(i, axes);
      }

      raf = requestAnimationFrame(loop);
    };
    raf = requestAnimationFrame(loop);
    return () => cancelAnimationFrame(raf);
  }, [duration]);

  return (
    <div ref={containerRef} className={styles.section}>
      <span className={styles.breatheWord}>JUANEMO</span>
    </div>
  );
}
```

**Noise layer for breathing:** Add a filtered white noise source (Tone.Noise('white') → Tone.Filter(800, 'bandpass') → Tone.Gain(-35) → master) that swells on inhale and fades on exhale. Modulate its gain with the same cosine curve. This makes the breathing literally sound like breath.

---

## Step 5: Wire Audio to Sections B, C, D, E

### Section B (Proximity + Drift)
Already has per-letter axis tracking and proximity detection. Add:
- `updateLetterVoice(i, axes)` in the RAF loop after axis calculation
- When a letter's distance to cursor < 250px (the influence radius), call `setVoiceBoost(i, true)`. When outside, `setVoiceBoost(i, false)`.

### Section C (Mouse Axes)
All letters share the same axes. In the RAF loop:
```typescript
const axes = { wght: currentWght, wdth: currentWdth, opsz: currentOpsz };
for (let i = 0; i < LETTERS.length; i++) {
  updateLetterVoice(i, axes);
}
```
Result: all voices move in unison = a shifting chord cluster. Tilting the phone is like playing a theremin.

### Section D (Per-Char Hover)
- On touch sweep or CSS hover enter: the affected letter's voice should drop to minimum values:
  ```typescript
  updateLetterVoice(i, { wght: 900, wdth: 25, opsz: 8 }); // collapsed = deep, muffled, distant
  ```
- On hover/touch leave: restore to current section axes (read from inline style or stored ref)
- Sweep across the word = a wave of silence moving through the stereo field

### Section E (Expand Entrance)
- On animation start (mount or replay): set all voices to collapsed state:
  ```typescript
  for (let i = 0; i < LETTERS.length; i++) {
    updateLetterVoice(i, { wght: 300, wdth: 25, opsz: 8 }); // ultra-condensed = high, muffled
  }
  ```
- Over the 1.8s animation duration, progressively update voices to expanded state:
  ```typescript
  // Stagger: letter i starts at i * STAGGER ms, reaches full at i * STAGGER + 1800 ms
  updateLetterVoice(i, { wght: 900, wdth: 151, opsz: 144 }); // full expansion = low, bright, present
  ```
- The audio bloom should mirror the visual expansion — letters "open up" sonically

---

## Step 6: Haptic Feedback

Add a helper at the top of GenerativeType.tsx:

```typescript
function hapticTick(ms: number = 15): void {
  if (typeof navigator !== 'undefined' && 'vibrate' in navigator) {
    navigator.vibrate(ms);
  }
}
```

### Where to call it:
- **Section A:** In the timer loop, when a letter transitions from "shift" to "hold" phase → `hapticTick(15)`. One tick per letter, staggered.
- **Section B:** When a letter crosses into the 250px proximity radius (transition from outside→inside) → `hapticTick(20)`. Track previous state to avoid retriggering on every frame.
- **Section D:** In the touch sweep handler, when a new letter enters the 40px touch radius → `hapticTick(10)`. Quick, light ticks as finger crosses letters.
- **Section C:** NO haptic. Continuous control.
- **Section E:** NO haptic. One-shot animation.
- **Section F:** NO haptic. Observational.

---

## Step 7: Shake-to-Reset

Add a `useDeviceMotion` hook or inline effect that detects sharp acceleration:

```typescript
useEffect(() => {
  if (typeof window === 'undefined') return;

  let lastShakeTime = 0;
  let shakeCount = 0;
  let shakeWindow = 0;
  let toastTimeout: ReturnType<typeof setTimeout>;
  const THRESHOLD = 15; // m/s²
  const COOLDOWN = 1000;
  const WINDOW = 500;
  const REQUIRED_SAMPLES = 2;

  const handler = (e: DeviceMotionEvent) => {
    const acc = e.accelerationIncludingGravity;
    if (!acc || acc.x == null || acc.y == null || acc.z == null) return;

    const magnitude = Math.sqrt(acc.x ** 2 + acc.y ** 2 + acc.z ** 2);
    // Subtract gravity (~9.8) and check if remaining force exceeds threshold
    if (Math.abs(magnitude - 9.8) > THRESHOLD) {
      const now = Date.now();
      if (now - shakeWindow > WINDOW) {
        shakeCount = 0;
        shakeWindow = now;
      }
      shakeCount++;

      if (shakeCount >= REQUIRED_SAMPLES && now - lastShakeTime > COOLDOWN) {
        lastShakeTime = now;
        onShake(); // callback — triggers shuffle (A) or replay (E)
      }
    }
  };

  window.addEventListener('devicemotion', handler);
  return () => window.removeEventListener('devicemotion', handler);
}, [onShake]);
```

**Section A:** `onShake` increments a local shuffle trigger (same effect as pressing the shuffle control).
**Section E:** `onShake` increments `replayKey` equivalent.

**Toast:** Show a small "Shook!" label that fades in/out over 1.5s. Only on first shake per session. Use a ref to track `hasShownToast`.

---

## Step 8: Pinch-to-Optical-Size (Section C)

Section C currently maps X→width, Y→weight. Add optical size as a third dimension via pinch gesture.

```typescript
// Track active pointers
const pointersRef = useRef<Map<number, { x: number; y: number }>>(new Map());
const lastPinchDistRef = useRef<number | null>(null);
const opszRef = useRef(76); // midpoint of 8–144

const handlePointerDown = (e: React.PointerEvent) => {
  pointersRef.current.set(e.pointerId, { x: e.clientX, y: e.clientY });
};

const handlePointerMove = (e: React.PointerEvent) => {
  pointersRef.current.set(e.pointerId, { x: e.clientX, y: e.clientY });

  if (pointersRef.current.size >= 2) {
    // Pinch: calculate distance between first two pointers
    const pts = Array.from(pointersRef.current.values());
    const dist = Math.hypot(pts[1].x - pts[0].x, pts[1].y - pts[0].y);

    if (lastPinchDistRef.current !== null) {
      const delta = dist - lastPinchDistRef.current;
      // Map delta to optical size change: ~0.5 opsz units per pixel of pinch
      opszRef.current = Math.max(8, Math.min(144, opszRef.current + delta * 0.5));
    }
    lastPinchDistRef.current = dist;
  }
  // Single pointer: existing tilt/touch→weight/width behavior unchanged
};

const handlePointerUp = (e: React.PointerEvent) => {
  pointersRef.current.delete(e.pointerId);
  if (pointersRef.current.size < 2) lastPinchDistRef.current = null;
};
```

**Desktop:** Map scroll wheel to optical size:
```typescript
const handleWheel = (e: WheelEvent) => {
  e.preventDefault();
  opszRef.current = Math.max(8, Math.min(144, opszRef.current - e.deltaY * 0.2));
};
```

Add `touch-action: none` to the Section C container to prevent browser zoom fighting with pinch gesture.

---

## Step 9: Stillness Reward (Section B)

In SectionProximity, add a DeviceMotion listener that tracks running acceleration average:

```typescript
const accelHistoryRef = useRef<number[]>([]);
const isStillRef = useRef(false);
const STILLNESS_THRESHOLD = 0.3; // m/s²
const STILLNESS_DURATION = 3000; // ms
const STILLNESS_SAMPLES = 60; // ~1s at 60fps equivalent

// In devicemotion handler:
const magnitude = Math.abs(Math.sqrt(x**2 + y**2 + z**2) - 9.8);
accelHistoryRef.current.push(magnitude);
if (accelHistoryRef.current.length > STILLNESS_SAMPLES) accelHistoryRef.current.shift();

const avg = accelHistoryRef.current.reduce((a, b) => a + b, 0) / accelHistoryRef.current.length;

if (avg < STILLNESS_THRESHOLD) {
  // Start or continue stillness timer
  if (!stillnessStartRef.current) stillnessStartRef.current = Date.now();
  if (Date.now() - stillnessStartRef.current > STILLNESS_DURATION) {
    isStillRef.current = true;
    // Trigger: drift stops, proximity fades, letters settle to midpoint
  }
} else {
  stillnessStartRef.current = null;
  if (isStillRef.current) {
    isStillRef.current = false;
    // Re-activate drift and proximity over 1s
  }
}
```

**When still:** Lerp all letter axes toward midpoint values over 1s. Set all voice boosts off. Converge all voices to a quiet unison (all same frequency). Disable proximity influence.

**When movement resumes:** Fade drift and proximity back in over 1s. Voices diverge back to their individual positions.

**Desktop:** Track `mousemove` timestamps. If no mouse movement for 5s, trigger stillness.

---

## Step 10: Screen Wake Lock

Add this to the **main `GenerativeType()` function** (not per-section — it should persist across section changes):

```typescript
useEffect(() => {
  let wakeLock: WakeLockSentinel | null = null;

  const request = async () => {
    try {
      if ('wakeLock' in navigator) {
        wakeLock = await navigator.wakeLock.request('screen');
      }
    } catch {
      // Not supported or failed — silent fallback
    }
  };

  request();

  const handleVisibility = () => {
    if (document.visibilityState === 'visible') request();
  };
  document.addEventListener('visibilitychange', handleVisibility);

  return () => {
    wakeLock?.release();
    document.removeEventListener('visibilitychange', handleVisibility);
  };
}, []);
```

**Note:** Consider adding this to `ExperimentFrame.tsx` instead if you want it for ALL experiments. But for now, keep it in GenerativeType to limit scope.

---

## Step 11: Ambient-Reactive Color Shift

### CSS
Add custom properties to the section container based on color scheme:

```css
@media (prefers-color-scheme: dark) {
  .section {
    --type-color: var(--color-bone);
  }
}
@media (prefers-color-scheme: light) {
  .section {
    --type-color: var(--color-gunmetal);
  }
}
```

Update all section word classes (`.driftWord`, `.proxWord`, `.mouseWord`, etc.) to use `color: var(--type-color, var(--color-dun))`.

### Audio
On init, check color scheme and set waveform:

```typescript
const isDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
setWaveform(isDark ? 'triangle' : 'sine');

// Also listen for changes:
window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', (e) => {
  setWaveform(e.matches ? 'triangle' : 'sine');
});
```

Triangle wave has more harmonic content than sine — slightly warmer, buzzier. The difference is subtle but adds character in dark/night mode.

---

## What NOT to Do

1. **No metronome, tempo, or beat.** This is ambient. No rhythmic elements whatsoever.
2. **No chord progressions or note names.** Voices are defined by continuous frequency values, not musical notes.
3. **No canvas.** EXP-01 is DOM-based. All visual rendering is CSS on `<span>` elements.
4. **No separate component files.** Keep all section functions inside `GenerativeType.tsx`. Add new helpers/hooks at the top.
5. **No changes to `ExperimentControlsContext`.** The sound toggle is local state in GenerativeType.
6. **No changes to `useDeviceOrientation.ts`.** Shake detection uses `DeviceMotionEvent`, which is a separate API — add it inline or as a new hook.
7. **No Tone.js Transport.** Transport is for tempo-synced playback. This experiment has no tempo.
8. **Don't forget `dispose()`.** Every Tone.js node must be disposed on unmount. Use a cleanup ref pattern.
9. **Don't block first paint on audio.** Audio init is lazy — only after first user gesture. The experiment must be fully usable without sound.
10. **Don't fight existing CSS transitions.** The 80ms transition on font-variation-settings means axis values arrive slightly smoothed. This is GOOD for audio — it prevents jitter. Read the computed style or track target values, don't try to sample mid-transition.

---

## Acceptance Criteria

### Audio (AU.1–AU.14)
See `Specs/EXP01_UPGRADE.md` — 14 criteria covering engine API, per-letter voices, axis mappings, section-specific behaviors, crossfades, disposal.

### Mobile (MO.1–MO.16)
See `Specs/EXP01_UPGRADE.md` — 16 criteria covering haptics, shake, pinch, stillness, wake lock, speed control wiring, ambient-reactive, backward compatibility.

**Total: 30 acceptance criteria.**

---

## Build Order Summary

| Step | What | Priority |
|------|------|----------|
| 1 | `typographyAudio.ts` — audio engine | 🔴 Core |
| 2 | Sound toggle UI | 🔴 Core |
| 3 | Wire audio → Section A (Drift) | 🔴 Core — validate mapping |
| 4 | Wire audio → Section F (Breathing) + fix speed control | 🔴 Core — most distinctive audio |
| 5 | Wire audio → Sections B, C, D, E | 🟡 Important |
| 6 | Haptic feedback | 🟡 Important |
| 7 | Shake-to-reset | 🟢 Enhancement |
| 8 | Pinch-to-optical-size | 🟢 Enhancement |
| 9 | Stillness reward | 🟢 Enhancement |
| 10 | Screen Wake Lock | 🟢 Enhancement (quick) |
| 11 | Ambient-reactive color shift | 🟢 Enhancement |
| 12 | Test iOS Safari + Android Chrome | 🔴 Core |

**If time is limited:** Steps 1–5 are the essential upgrade. Steps 6–11 are the polish layer.

---

## Builder Notes Section

*(To be filled in by the builder after implementation. Document all deviations from this prompt.)*

### Deviations

| # | Spec Said | Builder Did | Why |
|---|-----------|-------------|-----|
| | | | |

### Known Issues

-
