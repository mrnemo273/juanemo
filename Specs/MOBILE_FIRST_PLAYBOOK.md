# Mobile-First Interaction Playbook

**Purpose:** Reference document for all future experiment builders. Before building any section, review this playbook for mobile interaction ideas to incorporate. The goal: every experiment should feel *better* on a phone than on a desktop — not just "adapted."

**Context:** The Flash-era pioneers (Yugo Nakamura, Joshua Davis, hi-res.net, 2Advanced) built their work for mouse-and-keyboard. Their genius was in making the screen feel alive — naturalism, surprise, progressive revelation, sound-reactive visuals. We have everything they had plus a device that lives in your hand, knows which way it's pointing, can vibrate, hear your voice, measure light, and feel how hard you're pressing. This is the advantage.

---

## Part 1: What Flash Got Right (And How It Translates)

### The Five Flash Principles

| Principle | Flash-era example | Mobile translation |
|-----------|------------------|--------------------|
| **Naturalism** | Yugo Nakamura's wind/water simulations reacted to cursor with organic physics | Device tilt IS wind. Gravity IS real. The phone's physical orientation drives the simulation — no metaphor needed. |
| **Progressive Revelation** | hi-res.net's sites unfolded over time; you discovered new layers by exploring | Gesture discovery — pinch to reveal a hidden layer, shake to reset, rotate the phone to unlock a new view. Reward physical curiosity. |
| **Sound as Material** | Joshua Davis's Praystation used generative audio as a core design material, not decoration | Spatial audio via Web Audio API — sound pans as you tilt. Haptic feedback synced to audio events. The phone becomes an instrument. |
| **Surprise & Delight** | 2Advanced's cinematic transitions, unexpected animation responses | Haptic pulses on collisions. Screen flash synced to chord changes. Vibration patterns that match musical rhythm. Things you can *feel*. |
| **The Cursor as Brush** | Nearly all Flash sites treated the cursor as a creative tool, not a pointer | The entire phone is the brush. Tilt to paint gravity. Touch with varying pressure for intensity. Two fingers to reshape. The body is the input device. |

### Key Insight

Flash sites were screen-only experiences. Juanemo experiments are *physical* experiences. The phone is held, tilted, tapped, shaken — the body is always involved. Every experiment should have at least one moment where the user thinks "I can't do this on a laptop."

---

## Part 2: Mobile API Inventory

### Tier 1 — Use in Every Experiment

These APIs are well-supported, low-friction, and should be default considerations for every section.

#### DeviceOrientation / DeviceMotion
- **What:** `alpha` (compass), `beta` (front-back tilt, -180°–180°), `gamma` (left-right tilt, -90°–90°). DeviceMotion adds `acceleration` and `rotationRate`.
- **Support:** All modern mobile browsers. Requires `DeviceOrientationEvent.requestPermission()` on iOS 13+.
- **Current Juanemo usage:** Tilt-to-gravity in Code Chords sections A–D.
- **Untapped ideas:**
  - **Compass heading** (`alpha`) — rotate the phone to rotate a visual element (Circle of Fifths in Giant Steps)
  - **Shake detection** — threshold `acceleration` magnitude to trigger events (Flock already does this with grab-shake)
  - **Tilt-mapped audio parameters** — map beta/gamma to reverb mix, filter cutoff, or tempo. The phone becomes a physical knob.
  - **Leveling interaction** — hold the phone perfectly flat to trigger a special state (all orbs settle to center, audio goes quiet). Reward stillness.
  - **Rapid rotation detection** — spin the phone 360° to trigger a chord change or visual explosion

#### Touch Events / Pointer Events
- **What:** Multi-touch with up to 10 simultaneous contact points. Each touch has `clientX`, `clientY`, `force` (0.0–1.0 on supported devices), `radiusX`, `radiusY`.
- **Support:** Universal on mobile.
- **Current Juanemo usage:** Basic tap/drag in Code Chords.
- **Untapped ideas:**
  - **Two-finger pinch** — zoom into the particle field, revealing micro-detail (individual waveforms, note labels, frequency values)
  - **Two-finger rotate** — physically rotate the chord voicing (shift all notes up/down by the rotation angle mapped to semitones)
  - **Multi-touch chord playing** — each finger placed on screen spawns/activates an orb. Five fingers = five notes. Lift fingers to remove notes.
  - **Touch pressure** — harder press = louder note, bigger orb, more intense color. Light touch = piano/pp, hard press = forte/ff. (`Touch.force`, iOS Safari + some Android)
  - **Swipe velocity** — fast swipe scatters orbs, slow swipe gently nudges. Map swipe speed to audio attack envelope.
  - **Touch area** — `radiusX/Y` tells you if it's a fingertip (small) or a thumb/palm (large). Could map to different timbres.

#### Vibration API
- **What:** `navigator.vibrate(pattern)` — accepts a single duration or an array of [vibrate, pause, vibrate, pause...] in ms.
- **Support:** Android Chrome, Firefox. NOT supported on iOS Safari.
- **Current Juanemo usage:** None.
- **Ideas for every experiment:**
  - **Collision haptics** — short pulse (30ms) when orbs collide. Makes collisions feel physical.
  - **Chord change pulse** — medium pulse (80ms) on chord change. Syncs the visual flash to a physical sensation.
  - **Metronome haptic** — subtle tick (15ms) on each beat. You can feel the rhythm with your eyes closed.
  - **Dissonance buzz** — in Magnets, when you force dissonant orbs together, escalating vibration pattern (20, 10, 30, 10, 50ms). Release = silence. Tension made physical.
  - **Bass frequency rumble** — longer, softer vibration (100ms) synced to bass notes. Short, sharp vibration for high notes.

#### Web Audio API (Spatial)
- **What:** `PannerNode` + `AudioListener` for 3D positioning. HRTF panning model for binaural realism.
- **Support:** All modern browsers. Best with headphones.
- **Current Juanemo usage:** Tone.js mono synths (Code Chords A/C/D), stereo panners (Piano Split B).
- **Untapped ideas:**
  - **Spatial orb audio** — each orb's note pans based on its canvas position (left orb = left ear, right orb = right ear, top = reverb, bottom = dry). With headphones, you *hear* the spatial arrangement.
  - **Head-tracking audio** — combine DeviceOrientation with AudioListener rotation. As you turn your head, the soundfield stays fixed in space. Orbs sound like they're in the room.
  - **Distance-based volume** — orbs closer to screen center are louder. Tilt the phone to "listen" to different orbs.
  - **Doppler effect** — fast-moving orbs (Flock) pitch-shift slightly as they pass. Subtle but immersive.

#### Screen Orientation API
- **What:** Detect portrait/landscape, lock to a specific orientation.
- **Support:** Chrome, Firefox, Opera (not iOS Safari for locking).
- **Ideas:**
  - **Orientation-triggered mode switch** — rotating phone to landscape activates a different view (e.g., waveform visualizer, piano keyboard, timeline view)
  - **Landscape = wide canvas** — some experiments could offer an expanded "widescreen" mode with more orbs or wider separation
  - **Rotation as interaction** — in Generative Type, rotating the phone 90° could trigger axis changes (width becomes weight, weight becomes optical size)

---

### Tier 2 — Use When Thematically Relevant

These APIs are more specialized. Use them when they genuinely enhance the experiment's concept.

#### Ambient Light Sensor
- **What:** Reports ambient illuminance in lux. Dark room ≈ 0–50 lux. Bright daylight ≈ 10,000+ lux.
- **Support:** Chrome (behind flag), limited. Requires `AmbientLightSensor` from Generic Sensor API.
- **Ideas:**
  - **Dark mode physics** — in a dark room, orbs glow brighter, move slower (contemplative). In bright light, they're dimmer but faster (energetic).
  - **Light-reactive colors** — shift the color palette based on ambient light. Dark = warm tones (DUN, BITTERSWEET). Light = cool tones.
  - **Concert mode** — detect very low light (phone held up at a concert) and switch to a minimal, beautiful screensaver-like mode.
  - **Shadow play** — cover the phone's light sensor with your hand → orbs scatter into darkness. Uncover → they drift back.

#### Geolocation API
- **What:** Latitude, longitude, altitude, heading, speed. High accuracy available.
- **Support:** Universal (requires permission).
- **Ideas:**
  - **Location-seeded generative art** — your GPS coordinates seed the random number generator, so the experiment looks different everywhere you go.
  - **Speed-reactive** — if you're walking/driving, the experiment responds to your speed. Walking pace = gentle drift. Car speed = streaking particles.
  - **Cardinal direction** — compass heading maps to chord progression position. Face north = tonic. Face east = subdominant. Physical wayfinding becomes harmonic navigation.
  - **Altitude** — higher elevation = higher pitched, thinner sound. Sea level = rich, full harmony. (Very niche but magical for the right experiment.)

#### Web Speech API
- **What:** `SpeechRecognition` for voice input, `SpeechSynthesis` for text-to-speech.
- **Support:** Chrome, Safari, Edge. Recognition requires online connection in most browsers.
- **Ideas:**
  - **Voice-to-note** — hum or sing a pitch, and the experiment detects it and spawns an orb at that frequency. Your voice enters the chord.
  - **Spoken chord changes** — say "C major seven" and the chord changes. Hands-free conducting.
  - **Microphone amplitude** — use `AnalyserNode` (Web Audio, not Speech API) to detect ambient sound level. Loud room = agitated particles. Quiet room = calm drift. The environment shapes the art.

#### Magnetometer (Generic Sensor API)
- **What:** Measures magnetic field strength in microtesla on x/y/z axes.
- **Support:** Chrome on Android (behind flag). Very limited.
- **Ideas:**
  - **Compass-driven rotation** — for Giant Steps Circle of Fifths: the circle physically aligns with magnetic north. Rotating your body rotates the harmonic space.
  - **Metal detection play** — bring the phone near a metal object and watch the visualization react to magnetic field changes.

---

### Tier 3 — Experimental / Future-Facing

These have limited support today but are worth monitoring and noting in specs for future implementation.

#### WebXR Device API
- **What:** Augmented reality overlays on camera feed. Surface detection, hit testing, light estimation.
- **Support:** Chrome on Android (ARCore). Not iOS Safari.
- **Ideas:**
  - **AR orbs** — place chord orbs on your desk, walk around them, hear spatial audio change as you move.
  - **Surface-reactive** — orbs bounce off detected surfaces in your room.

#### Touch.force / Pressure
- **What:** Force value 0.0–1.0 per touch point. 3D Touch (older iPhones), Force Touch (some Android).
- **Support:** iOS Safari, some Android Chrome. Inconsistent.
- **Ideas:**
  - **Velocity mapping** — press harder = louder audio, more intense visuals. Like a real instrument.
  - **Deep press to pin** — in Magnets, hard press pins an orb (instead of tap-to-toggle). More intuitive.

#### Screen Wake Lock API
- **What:** Prevents the screen from dimming/sleeping.
- **Support:** Chrome, Edge, Safari 16.4+.
- **Use:** Every experiment should request a wake lock while active. The screen should never go dark during an experience. This is table stakes, not a feature — implement it globally.

#### Web NFC
- **What:** Read/write NFC tags.
- **Support:** Chrome on Android only.
- **Ideas:**
  - **Shareable presets** — tap phones together to share a chord progression or experiment configuration.
  - **Physical tokens** — NFC stickers that load specific experiments when scanned.

---

## Part 3: Interaction Patterns for Builders

### Pattern Library

These are reusable interaction patterns. When building a new section, pick 2–3 that fit the concept.

#### P1: Tilt-as-Physics
Map device orientation directly to a physical force in the simulation. Beta → vertical gravity, gamma → horizontal gravity. This is already used in Code Chords but should be the DEFAULT for every particle-based experiment.

```
Implementation: DeviceOrientation → beta/gamma → force vector → apply to all particles
Fallback: Touch drag creates a directional force from touch point
```

#### P2: Shake-to-Reset
Detect sharp acceleration spike (magnitude > 15 m/s²) to trigger a dramatic reset — orbs scatter, new chord loads, or configuration randomizes. The physical gesture of shaking matches the "clear the Etch-a-Sketch" mental model.

```
Implementation: DeviceMotion → acceleration magnitude > threshold → trigger callback
Fallback: Double-tap empty canvas area
```

#### P3: Pinch-to-Zoom
Two-finger pinch zooms the canvas, revealing micro-detail at close range or macro-overview when zoomed out. Different levels of zoom could show different information layers.

```
Implementation: Pointer Events → track two pointer distance delta → scale canvas transform
Fallback: +/- buttons or scroll wheel on desktop
```

#### P4: Rotate-to-Transform
Two-finger rotation maps to a parameter. In Giant Steps, it could rotate the Circle of Fifths. In Generative Type, it could rotate the font axis space.

```
Implementation: Track angle between two touch points frame-over-frame
Fallback: Scroll wheel or slider on desktop
```

#### P5: Pressure-as-Intensity
Map touch force to the intensity of whatever the user is doing — volume, brightness, orb size, speed, color saturation. Light touch = subtle. Hard press = dramatic.

```
Implementation: Touch.force (0.0-1.0) || PointerEvent.pressure → map to parameter
Fallback: Single intensity level (force=0.5 default) on non-supporting devices
```

#### P6: Haptic Rhythm
Sync vibration pulses to the metronome, chord changes, or collisions. The user feels the music through the device.

```
Implementation: navigator.vibrate() called on audio events (beat, collision, chord change)
Fallback: Visual-only feedback (flash, glow). No vibration on iOS.
Android pattern examples:
  Beat tick:    [15]
  Collision:    [30]
  Chord change: [50, 30, 80]
  Dissonance:   [20, 10, 30, 10, 50, 10, 70]
```

#### P7: Orientation-Mode-Switch
Detect portrait↔landscape change and dramatically alter the experience. Portrait = default. Landscape = reveals a hidden layer, alternate view, or bonus mode.

```
Implementation: screen.orientation.addEventListener('change', ...) || matchMedia('(orientation: landscape)')
Fallback: Always show default mode on desktop
```

#### P8: Spatial Audio Positioning
Map orb canvas positions to stereo/spatial audio panning. Left-side orbs sound left, right-side sound right. With headphones, the spatial arrangement becomes audible.

```
Implementation: PannerNode per voice, position updated each frame from orb x/y
Fallback: Simple stereo pan (already in Piano Split)
```

#### P9: Ambient-Reactive
Use ambient light sensor or time-of-day (as fallback) to subtly shift the experience. Night = contemplative, slow, warm. Day = energetic, bright, cool.

```
Implementation: AmbientLightSensor → lux → map to parameters
Fallback: Use system dark/light mode preference, or time-of-day from Date()
```

#### P10: Stillness Reward
Detect when the device is held perfectly still (acceleration ≈ 0 for 3+ seconds) and trigger a special state — particles settle, audio simplifies, a hidden element appears. Reward patience and calm.

```
Implementation: DeviceMotion → running average of acceleration magnitude → below threshold for N seconds
Fallback: No cursor movement for N seconds on desktop
```

---

## Part 4: Per-Experiment Recommendations

### EXP-01: Generative Typography (Sections A–F)

**Current mobile support:** Tilt for proximity-based axis manipulation (Section B). Touch/drag as cursor replacement. CSS hover states need touch adaptation (Section D).

**Recommended additions:**
- **All sections:** Add generative ambient sound — each letter could have a subtle tone based on its current axis values. As axes drift, the soundscape evolves.
- **Section A (Generative Drift):** P6 (Haptic Rhythm) — subtle pulse on each letter's shift event. P10 (Stillness Reward) — hold phone still and letters freeze, revealing their current axis values.
- **Section B (Proximity + Drift):** Already tilt-enabled. Add P5 (Pressure-as-Intensity) — harder touch = stronger proximity effect radius.
- **Section C (Mouse-Responsive Axes):** P1 (Tilt-as-Physics) is already the core mechanic. Add P7 (Orientation-Mode-Switch) — landscape maps tilt to *different* axes than portrait.
- **Section D (Per-Character Hover):** Needs rethinking for mobile. Touch-drag works but misses CSS hover's elegance. Consider: hold phone flat, tilt slightly in a direction to "hover" the closest letter to that direction. The phone becomes a tray of letters that slide around.
- **Section E (Expand Entrance):** P2 (Shake-to-Reset) — shake to replay the entrance animation. More satisfying than a button.
- **Section F (Axis Breathing):** P6 (Haptic Rhythm) — sync haptic pulse to breathing cycle. Phone physically "breathes" with the letters.

### EXP-02: Code Chords (Sections A–G)

**Current mobile support:** Tilt-to-gravity (all sections). Touch as cursor replacement. Tap-to-pin (Magnets).

**Recommended additions (apply globally to all sections):**
- **P6 (Haptic Rhythm):** Every section should vibrate on collision (30ms), chord change (50ms), and optionally on metronome beat (15ms). This makes the music tactile.
- **P8 (Spatial Audio Positioning):** Every section should pan audio based on orb position. With headphones, you hear the spatial arrangement. This is a massive upgrade to immersion.
- **P3 (Pinch-to-Zoom):** Zoom into the orb field to see individual orbs up close — labels, frequency values, waveforms.
- **Screen Wake Lock:** The experiments should never let the screen sleep. Implement globally.

**Per-section specifics:**
- **Section E (Magnets):** P5 (Pressure-as-Intensity) — harder press while dragging = stronger override of magnetic forces. Light drag barely moves the orb. Hard drag overrides all repulsion.
- **Section F (Freeze & Release):** P10 (Stillness Reward) — freeze triggered by holding phone still. Natural match for the concept.
- **Section G (Rain):** P1 (Tilt-as-Physics) — tilt determines which direction rain falls. Flip phone upside down = rain falls upward.

### EXP-03: Giant Steps (Sections GS.1–GS.4)

**This experiment was conceived with Coltrane Changes — it should be the most mobile-forward experiment.**

**Recommended:**
- **GS.1 (Coltrane Circle):** P4 (Rotate-to-Transform) — two-finger rotate physically rotates the Circle of Fifths. Compass heading (P1/Magnetometer) aligns the circle to magnetic north. Walking in a circle changes the chord.
- **GS.2 (Three-Body Problem):** P1 (Tilt-as-Physics) — tilt adds gravitational bias to the three-body system. P6 (Haptic Rhythm) — haptic escalation as bodies approach collision. P10 (Stillness Reward) — hold still and the system finds a stable orbit.
- **GS.3 (Chromatic Bridges):** P5 (Pressure-as-Intensity) — control the chromatic bridge speed/intensity with touch pressure. Light touch = slow chromatic walk. Hard press = rapid run.
- **GS.4 (Mirror Symmetry):** P7 (Orientation-Mode-Switch) — portrait shows one half of the mirror, landscape reveals both halves. The physical rotation of the phone "opens" the mirror.

---

## Part 5: Implementation Checklist for Builders

Every new experiment section MUST address these items. Copy this checklist into your builder prompt.

### Required (Every Section)
- [ ] **Screen Wake Lock** — request on mount, release on unmount
- [ ] **DeviceOrientation permission** — iOS `requestPermission()` flow with "Enable Motion" button
- [ ] **Touch fallback** — every tilt interaction must have a touch alternative
- [ ] **Viewport-responsive sizing** — orbs, fonts, radii all scale with viewport. Test 375px (iPhone SE) through 430px (iPhone Pro Max)
- [ ] **No hover-dependent interactions** — anything triggered by `:hover` needs a touch equivalent
- [ ] **Spatial audio panning** — orb position maps to stereo pan at minimum

### Recommended (Pick 2–3 Per Section)
- [ ] **Haptic feedback** — vibrate on collisions, chord changes, and/or beat. Android only; degrade gracefully.
- [ ] **Pinch-to-zoom** — reveal detail layers at different zoom levels
- [ ] **Shake-to-reset** — satisfying physical gesture for resetting/randomizing
- [ ] **Pressure sensitivity** — map Touch.force to intensity parameter
- [ ] **Orientation mode switch** — different experience in portrait vs landscape
- [ ] **Stillness detection** — reward holding the phone still
- [ ] **Multi-touch** — two or more fingers do something different than one finger

### Future-Ready (Note in Spec, Implement When Support Improves)
- [ ] **Ambient Light Sensor** — adapt visuals to lighting conditions
- [ ] **Magnetometer/Compass** — heading-based rotation
- [ ] **WebXR AR** — place experiment in physical space
- [ ] **Web NFC** — share configurations between devices
- [ ] **Voice input** — spoken commands or hummed pitches

---

## Part 6: The Philosophy

The Flash-era web was magic because it made the screen feel alive. The mobile-first web should make the *device* feel alive. The phone should feel like an instrument, a window, a toy, a partner. Not a viewport.

Every experiment should have a "phone moment" — something that only works because you're holding a phone. Tilt it, shake it, press it, spin it, bring it into the dark, hold it still. These physical gestures create an intimacy that cursor-based interaction never could. The Flash pioneers would have killed for this.

Build for the hand first. Adapt to the desk second.
