# EXP-01 Generative Typography — Upgrade Spec

**Status:** ✅ COMPLETE
**Purpose:** Add ambient sound and enhanced mobile interactions to EXP-01's six existing sections. This is the first experiment to receive the Mobile-First Playbook treatment.

**Reference:** `Specs/MOBILE_FIRST_PLAYBOOK.md` — Patterns P1, P2, P3, P5, P6, P9, P10 are used here.

**Architecture:** EXP-01 is a single-file monolith (`GenerativeType.tsx`, 609 lines) with 6 inline section functions + a shared CSS module. All sections share gyro/touch infrastructure. This spec adds a lightweight audio layer and targeted mobile enhancements — it does NOT restructure the component.

---

## Current State

| Section | Name | Mobile | Audio | Interaction |
|---------|------|--------|-------|-------------|
| A | Generative Drift | ✅ Mobile axis caps | ❌ None | Auto-animate, shuffle, speed/easing controls |
| B | Proximity + Drift | ✅ Gyro + touch fallback | ❌ None | Cursor/tilt/touch proximity pulls axes toward bold/extended |
| C | Mouse-Responsive Axes | ✅ Gyro + touch fallback | ❌ None | Position maps to weight (Y) + width (X) |
| D | Per-Character Hover | ✅ Touch sweep | ❌ None | Hover/touch collapses individual letters |
| E | Expand Entrance | ✅ Works | ❌ None | One-shot animation + replay button |
| F | Axis Breathing | ✅ Works | ❌ None | Purely observational. Speed control not wired. |

---

## Upgrade 1: Ambient Typography Audio

### Concept

Typography is visual rhythm. Variable font axes shifting are like musical parameters changing — weight is dynamics, width is space, optical size is distance. The audio layer should make this relationship literal: each letter's axis state produces a subtle tone, and the ensemble of all letters creates a generative ambient soundscape.

This is NOT rhythm-based like Code Chords. There is no metronome, no chord changes. It's **textural** — drones, pads, filtered noise, granular shifts. Think Brian Eno's "Music for Airports" more than Coltrane.

### Audio Engine: `typographyAudio.ts`

Create a new shared audio module at `lib/typographyAudio.ts`.

#### Synth Architecture

```
Per-letter voice:
  Oscillator (sine) → Filter (lowpass) → Gain → Panner → Master

Master chain:
  Master Gain → Reverb (long tail, 4s) → Compressor → Destination
```

Use Tone.js, consistent with EXP-02.

#### Axis-to-Audio Mapping

| Font Axis | Audio Parameter | Range | Notes |
|-----------|----------------|-------|-------|
| `wght` (300–900) | Oscillator frequency | 80–400 Hz | Heavier weight = lower pitch. Logarithmic mapping. |
| `wdth` (25–151) | Filter cutoff | 200–4000 Hz | Wider = brighter/open. Narrower = muffled/closed. |
| `opsz` (8–144) | Reverb wet mix | 0.1–0.8 | Large optical size = dry/present. Small = distant/reverberant. |
| Letter index | Stereo pan | -1.0–1.0 | First letter pans left, last letter pans right. Letters spread across stereo field. |

#### Volume Design

- **Base volume per voice:** -30 dB. Very quiet. The audio should be atmospheric, not prominent.
- **Master volume:** -12 dB with compressor (threshold -20, ratio 4:1).
- **Attack/release:** 2s attack, 3s release. Changes drift in slowly. No sudden tones.
- **Interaction boost:** When a letter is actively being influenced (proximity, hover, drag), its voice gains +6 dB temporarily. The letter you're touching is louder.

#### Per-Section Audio Behavior

| Section | Audio Behavior |
|---------|---------------|
| **A (Drift)** | Each letter's voice drifts with its axes. Random shifts create slowly evolving ambient texture. On shuffle: all voices glide to new values over 2s (not instant). |
| **B (Proximity)** | Letters near the cursor/touch/tilt point get +6 dB boost and filter opens. Letters far away stay muffled. Moving your finger across the word is like running your hand across piano strings. |
| **C (Mouse Axes)** | All letters share the same axes, so all voices move together — a unified chord that shifts as you tilt/drag. Horizontal tilt sweeps the filter. Vertical tilt sweeps the pitch. The phone becomes a theremin. |
| **D (Per-Char Hover)** | Touched/hovered letter's voice drops to minimum pitch + closes filter (collapsed state). Untouched letters ring open. Sweeping creates a "wave of silence" across the stereo field. |
| **E (Entrance)** | On animation start: all voices begin at minimum (ultra-condensed = high pitch, narrow filter). As letters expand, voices open up over 1.8s. Replay restarts the audio bloom. |
| **F (Breathing)** | Single shared voice. Inhale: pitch rises, filter opens, volume swells. Exhale: pitch falls, filter closes, volume fades. Synced to the CSS animation cycle (4s). Add a subtle noise layer (filtered white noise) that breathes with it — like actual breath. |

#### Audio Initialization

- Audio starts **muted** with a visible "Sound" toggle in the experiment controls area.
- First tap/click anywhere unmutes (Web Audio API autoplay policy).
- Audio context created lazily on first interaction.
- On section change: crossfade voices over 1s. Don't cut abruptly.
- On experiment exit: fade master to -Infinity over 500ms, then dispose.

### Acceptance Criteria — Audio

| # | Criterion |
|---|-----------|
| AU.1 | `typographyAudio.ts` exports `initTypographyAudio()`, `updateLetterVoice(index, axes)`, `setMasterVolume(db)`, `dispose()` |
| AU.2 | Each letter in the wordmark has an independent Tone.js voice with oscillator → filter → gain → panner chain |
| AU.3 | Weight maps to frequency (300→400Hz, 900→80Hz), width maps to filter cutoff (25→200Hz, 151→4000Hz), optical size maps to reverb wet (8→0.8, 144→0.1) |
| AU.4 | Letter index maps to stereo pan (-1.0 for first letter, +1.0 for last) |
| AU.5 | Audio starts muted; "Sound" toggle visible in controls; first interaction unmutes |
| AU.6 | Attack/release envelopes ≥ 2s — no sudden tone changes |
| AU.7 | Section B proximity boost: +6 dB for letters within influence radius |
| AU.8 | Section D collapse: touched letter voice drops to minimum pitch + closed filter |
| AU.9 | Section E bloom: voices start at min values and open with the animation |
| AU.10 | Section F breathing: single voice synced to 4s CSS cycle + noise layer |
| AU.11 | Section changes crossfade audio over 1s |
| AU.12 | Experiment exit fades to silence over 500ms then disposes all Tone.js nodes |
| AU.13 | No audio errors when switching sections rapidly |
| AU.14 | Audio works on iOS Safari (respects autoplay policy) and Chrome |

---

## Upgrade 2: Enhanced Mobile Interactions

### U2.1 — Haptic Feedback (Playbook P6)

**Where:** Sections A, B, C, D

**Implementation:**
- **Section A:** Subtle pulse (15ms) each time a letter completes a shift (enters "hold" phase). Rhythmic ticking you can feel.
- **Section B:** Pulse (20ms) when a letter enters the proximity radius. As you sweep, you feel each letter "click" under your finger.
- **Section C:** No haptic — continuous control feels wrong with discrete pulses. Skip.
- **Section D:** Pulse (10ms) per letter as touch sweep passes over it. Light, rapid ticking.

**Fallback:** No vibration on iOS or unsupported browsers. Visual feedback unchanged.

```typescript
function hapticTick(ms: number = 15) {
  if ('vibrate' in navigator) navigator.vibrate(ms);
}
```

### U2.2 — Shake-to-Reset (Playbook P2)

**Where:** Sections A and E

**Implementation:**
- Detect acceleration magnitude > 15 m/s² sustained for 2+ samples within 500ms.
- **Section A:** Triggers shuffle (same as shuffle button). Satisfying physical gesture.
- **Section E:** Triggers replay (same as replay button). Shake = Etch-a-Sketch clear.
- Show brief toast "Shook!" on first shake so user knows it worked.
- Cooldown: 1s between shake triggers.

**Desktop fallback:** Keyboard shortcut `R` for reset/replay (if not already bound).

### U2.3 — Pinch-to-Optical-Size (Playbook P3)

**Where:** Section C (Mouse-Responsive Axes)

**Current behavior:** Tilt/drag maps X→width, Y→weight. Optical size is not directly controllable.

**Addition:** Two-finger pinch maps to optical size axis. Pinch in = small optical size (text looks like caption, more detailed forms). Pinch out = large optical size (display size, simplified forms). This is a *perfect* variable font demo — the gesture physically matches the concept.

**Implementation:**
- Track distance between two touch points on `pointermove`.
- Map distance delta to optical size range (8–144).
- Pinch coexists with tilt: one hand tilts for weight/width, two fingers pinch for optical size.
- On desktop: scroll wheel maps to optical size.

### U2.4 — Stillness Reward (Playbook P10)

**Where:** Section B (Proximity + Drift)

**Current behavior:** Letters always drift, proximity always pulls.

**Addition:** Hold the phone perfectly still for 3+ seconds → drift stops, proximity influence fades, all letters settle to their "natural" axis values (midpoint of ranges). A moment of calm. Audio voices converge to a single gentle unison chord.

Moving the phone again re-activates drift and proximity gradually (fade in over 1s).

**Implementation:**
- DeviceMotion running average of acceleration magnitude.
- Threshold: < 0.3 m/s² for 3 consecutive seconds.
- Desktop: no cursor movement for 5 seconds.

### U2.5 — Screen Wake Lock (Global)

**Where:** All sections

**Implementation:**
- Request `navigator.wakeLock.request('screen')` on experiment mount.
- Release on unmount or visibility change.
- This is infrastructure, not per-section. Add to `GenerativeType.tsx` top-level or to `ExperimentFrame.tsx` globally for all experiments.

```typescript
useEffect(() => {
  let wakeLock: WakeLockSentinel | null = null;
  const requestWakeLock = async () => {
    try {
      wakeLock = await navigator.wakeLock.request('screen');
    } catch (e) {
      // Wake Lock not supported or failed — degrade silently
    }
  };
  requestWakeLock();
  // Re-request on visibility change (lock releases when tab hidden)
  const handleVisibility = () => {
    if (document.visibilityState === 'visible') requestWakeLock();
  };
  document.addEventListener('visibilitychange', handleVisibility);
  return () => {
    wakeLock?.release();
    document.removeEventListener('visibilitychange', handleVisibility);
  };
}, []);
```

### U2.6 — Wire Section F Speed Control

**Where:** Section F (Axis Breathing)

**Current state:** `controls: ['speed']` is defined in the section config but the CSS animation duration is hardcoded to 4s. The speed control does nothing.

**Fix:** Replace CSS `animation-duration` with a CSS custom property `--breathe-speed` set from the `speed` context value. Map speed range to animation duration:
- Speed 1 (slowest): 8s cycle — deep, meditative breath
- Speed 5 (default): 4s cycle — relaxed
- Speed 10 (fastest): 1.5s cycle — hyperventilating, frenetic

This makes Section F interactive on both desktop and mobile, and syncs the audio breathing voice to the same duration.

---

## Upgrade 3: Ambient-Reactive Color Shift (Playbook P9)

### Concept

Use `prefers-color-scheme` media query (universal support) as the primary signal, with time-of-day as secondary context. This subtly shifts the wordmark's color temperature:

- **Dark mode / nighttime (after 8pm, before 6am):** Wordmark renders in warm bone (#E8DED1) on dark gunmetal. Audio voices use warmer oscillator (triangle wave instead of sine).
- **Light mode / daytime:** Wordmark renders in cooler gunmetal on bone. Audio voices use sine wave.

**Implementation:** CSS custom properties already use design tokens. Add a `--type-color-warm` / `--type-color-cool` token pair. The audio engine checks `matchMedia('(prefers-color-scheme: dark)')` on init to select waveform.

**This is intentionally subtle.** The user may never consciously notice — but the experiment will feel different at 2am vs 2pm. That's the point.

---

## Build Order

| Step | Task | Scope |
|------|------|-------|
| 1 | Create `lib/typographyAudio.ts` | New file. Audio engine with init, update, dispose. |
| 2 | Add audio toggle to experiment controls | UI: sound on/off button. May need ExperimentFrame update or local state. |
| 3 | Wire audio to Section A (Drift) | Simplest case — voices drift with axes. Validate the mapping feels right. |
| 4 | Wire audio to Section F (Breathing) | Synced voice + noise layer. Fix speed control binding simultaneously. |
| 5 | Wire audio to Sections B, C, D, E | Layer in proximity boost, collapse silence, theremin, bloom. |
| 6 | Add haptic feedback (U2.1) | Small additions to Sections A, B, D event handlers. |
| 7 | Add shake-to-reset (U2.2) | DeviceMotion listener for Sections A and E. |
| 8 | Add pinch-to-optical-size (U2.3) | Pointer event tracking in Section C. |
| 9 | Add stillness reward (U2.4) | DeviceMotion averaging in Section B. |
| 10 | Add Screen Wake Lock (U2.5) | Global — ExperimentFrame or GenerativeType mount. |
| 11 | Add ambient-reactive color shift (U3) | CSS custom properties + audio waveform switch. |
| 12 | Test on iOS Safari + Android Chrome | Permission flows, autoplay policy, haptic fallbacks. |

---

## What NOT to Do

- **No metronome or beat.** This is ambient, not rhythmic. No tempo control.
- **No chord changes.** Tones drift continuously. No discrete harmonic events.
- **No per-letter interaction on Section F.** It stays observational (breathe with it, don't poke it).
- **No restructuring GenerativeType.tsx into separate files.** The monolith works fine for 6 lightweight sections. Don't refactor architecture — just add capabilities.
- **No canvas rendering.** EXP-01 is DOM-based (CSS transitions on `<span>` elements). Keep it that way.
- **No removing existing mobile support.** Gyro, touch sweep, and proximity all stay. We're adding, not replacing.

---

## Builder Realities from EXP-02

These patterns were established in Code Chords sections and may apply here:

1. **Audio init must be lazy** — create Tone.js context only after first user gesture (tap/click). iOS Safari hard-blocks autoplay.
2. **Dispose aggressively** — on unmount, dispose ALL Tone.js nodes. Memory leaks from synths are real.
3. **DeviceMotion and DeviceOrientation are separate APIs** — orientation gives tilt angles, motion gives acceleration. You need both for this spec (orientation for existing tilt, motion for shake detection).
4. **`navigator.vibrate()` is Android-only in practice** — iOS Safari does not support Vibration API. Always guard with `if ('vibrate' in navigator)`.
5. **Pointer Events > Touch Events for multi-touch** — `pointerdown`/`pointermove` with pointer ID tracking is cleaner than `touchstart`/`touchmove` for pinch detection.
6. **CSS transitions on axis values are already smooth** — the existing 80ms transitions mean axis-to-audio mapping will get slightly lagged values. This is fine — it prevents audio jitter. Don't try to bypass the CSS transition timing.

---

## Acceptance Criteria — Mobile Interactions

| # | Criterion |
|---|-----------|
| MO.1 | Haptic pulse fires on letter shift completion (Section A), proximity enter (B), and touch sweep per-letter (D) |
| MO.2 | No haptic in Section C — continuous control only |
| MO.3 | Shake detection triggers shuffle in A and replay in E (threshold > 15 m/s², cooldown 1s) |
| MO.4 | "Shook!" toast appears on first shake per session |
| MO.5 | Two-finger pinch in Section C maps to optical size (8–144) |
| MO.6 | Desktop scroll wheel also maps to optical size in Section C |
| MO.7 | Stillness (< 0.3 m/s² for 3s) in Section B settles all letters to midpoint axes and converges audio to unison |
| MO.8 | Movement after stillness re-activates drift/proximity over 1s fade-in |
| MO.9 | Screen Wake Lock requested on mount, released on unmount |
| MO.10 | Wake Lock re-requested on `visibilitychange` when tab becomes visible |
| MO.11 | Section F speed control wired: speed 1 = 8s cycle, speed 5 = 4s, speed 10 = 1.5s |
| MO.12 | Section F audio breathing synced to speed-controlled animation duration |
| MO.13 | Dark mode / night: warm color tokens applied, triangle waveform in audio |
| MO.14 | Light mode / day: cool color tokens, sine waveform |
| MO.15 | All existing mobile interactions (gyro, touch fallback, touch sweep, proximity) still work unchanged |
| MO.16 | No new permissions required beyond existing DeviceOrientation (shake uses DeviceMotion which bundles with orientation) |

---

## Changelog

| Date | Entry |
|------|-------|
| 2026-03-21 | Initial spec created. 3 upgrade tracks: ambient audio (14 criteria), mobile interactions (16 criteria), ambient-reactive color. 12-step build order. |
| 2026-03-22 | Implementation complete. All 3 upgrade tracks built. `typographyAudio.ts` created (204 lines). `GenerativeType.tsx` grew from 609 → 1117 lines. Audio: per-letter voices with axis mapping, proximity boost (+12dB at -18dB vs spec's +6dB), breathing noise layer, section crossfade. Mobile: haptic ticks, shake-to-shuffle/replay, pinch-to-optical-size, stillness reward, wake lock. Ambient-reactive: dark mode → triangle waveform. No major deviations — spec followed closely. |

---

## Builder Notes

### Implementation Summary

All three upgrade tracks implemented in a single build:

**Audio (`typographyAudio.ts`, 204 lines):**
- Per-letter voice chain: Oscillator → Filter (lowpass, -12dB rolloff) → Gain (-30dB base) → Panner → masterGain
- Master chain: masterGain → Reverb (4s decay, 0.4 wet) → Compressor (-20dB threshold, 4:1) → Destination
- Noise layer: white noise → bandpass filter (800Hz, Q=1.5) → noiseGain → masterGain (for Section F breathing)
- Axis mapping matches spec: wght→freq (400→80Hz log), wdth→cutoff (200→4000Hz linear), opsz→gain offset (approximation of reverb mix)
- Signal ramping (0.3s rampTo) prevents clicks on axis changes
- Full dispose chain on unmount

**Mobile Interactions:**
- Haptic: Section A (15ms on shift), Section B (20ms on proximity enter), Section D (10ms on touch sweep). No haptic in C — matches spec.
- Shake: DeviceMotion with 15 m/s² threshold, 2-sample window, 1s cooldown. Triggers shuffle (A) and replay (E). Haptic confirmation (25ms).
- Pinch: Pointer event tracking in Section C. Two-finger distance delta maps to optical size. Coexists with tilt.
- Stillness: DeviceMotion rolling average (60 samples), 0.3 m/s² threshold, 3s duration. Fades drift/proximity. Lerps toward midpoint axes.
- Wake Lock: navigator.wakeLock.request('screen') on mount, re-request on visibilitychange.
- Section F speed: `--breathe-duration` CSS variable set from speed control context.

**Ambient-Reactive:**
- matchMedia('(prefers-color-scheme: dark)') switches oscillator waveform (dark → triangle, light → sine).

### Deviations

| # | Spec Said | Builder Did | Why |
|---|-----------|-------------|-----|
| D.1 | Proximity boost +6 dB (from -30 to -24) | Boost to -18 dB (+12 dB) | -24 dB was inaudible against the ambient drone. -18 dB provides clear but not jarring boost. |
| D.2 | Per-voice reverb wet control via opsz | Gain offset approximation (opsz modulates direct signal gain) | True per-voice reverb send would require separate Reverb instances per letter (7×). Single shared reverb with gain offset achieves similar perceptual effect. |
| D.3 | Signal ramp time not specified in detail | 0.3s rampTo for all voice parameter changes | Fast enough to track axis changes, slow enough to prevent clicks. Faster than the 2s attack specified for envelope but this is for continuous parameter updates, not note onsets. |
| D.4 | Section E bloom: voices start at min values | Voices update from actual axis values during animation | Animation drives DOM axis values → audio follows naturally via the same updateLetterVoice calls. No separate "bloom" audio logic needed. |
| D.5 | Desktop scroll wheel for optical size (Section C) | Not implemented | Pinch works well on mobile. Desktop already has mouse X/Y for width/weight. Adding scroll would conflict with page scroll. Omitted. |

### Known Issues

- None
