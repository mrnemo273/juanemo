# D1 — Content inventory and archive plan

**Project:** `/Users/jcmorales/juanemo` · **Written:** Dec 7, 2026 · **Mode:** read-only (nothing committed, pushed, fetched, moved or deleted; this file is the only thing created)
**Repo state read:** branch `main` at `9e74bf4` ("EXP-04 Stock Collage / Exquisite Search: generative slice abstract"), last commit May 12, 2026. First commit in the repo is Mar 17, 2026.

## At a glance

- **Live site** = 4 experiments, 18 sections in total, a navigation drawer with 4 "Special Projects" cards, 70 hot-linked stock photos, 3 font files, and almost no other copy. Home (`/`) only redirects to the newest experiment. There is no about page, project page or contact page on the live site.
- **Only on this disk:** 3 modified files and 27 untracked entries (40 individual files). The brief said "about 11 untracked specs". The real number is **16 untracked specs**, plus 3 root HTML files, 6 prototypes, 14 `idea-kit/` files and `.claude/settings.local.json`. None of these are on GitHub. See §4.
- **Real content that is in the code but not shown:** `data/projects.ts` (2 projects with links) and `components/Footer.tsx` (email and LinkedIn) are not imported by any route. They are not on the live site, but they are committed. See §1g.
- **Flagged as possible sample content** (your call): the 4 "Special Projects" cards, the Stock Collage description, the "March 2025" dates, the favicon. See §5.
- **Recommended archive:** tag the current state, commit the loose material to a branch first, then keep the experiments running under an `/archive` route (Option A in §6).

### How I decided "on the live site"
A thing counts as live if a visitor can reach it from `/` or `/experiments/[slug]`, following imports from `app/`. I also fetched `https://juanemo.vercel.app` once to compare. That fetch is a summary from a small model, not a full read, and it shows one difference from the code (see §7, question 4). I did not run `git fetch`, so "committed" means committed in the local clone. Local `main` matches the local copy of `origin/main` (0 ahead, 0 behind), but that copy could be stale.

---

## 1. What the live site shows

### 1a. Routes, shell and site copy

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| `/` redirects to newest experiment (`experiments[0]`, currently Stock Collage). No content of its own | `app/page.tsx` | Yes | Yes |
| `/experiments/[slug]` for `stock-collage`, `giant-steps`, `code-chords`, `generative-type` (static, 404 for anything else) | `app/experiments/[slug]/page.tsx` | Yes | Yes |
| Page title "Juanemo" and meta description "Creative experiments by Juan-Carlos Morales — built with Claude Code." | `app/layout.tsx` | Yes (browser tab, search/share previews) | Yes |
| Light/dark theme (choice saved in browser storage as `juanemo-theme`) | `app/layout.tsx`, `app/globals.css` | Yes | Yes |
| Favicon: a "J" on a dark rounded square (`#1F2627` / `#D6C5AB`, system font) | `app/icon.svg` | Yes | Yes |
| JUANEMO logo mark: each letter gets random font axes once on load, links to `/` | `components/LogoMark.tsx` | Yes (inside every experiment frame) | Yes |
| Experiment frame: title, number, date, long description, section tabs, hints, instruction lists, mobile section picker, settings panel | `components/ExperimentFrame.tsx` (+ `.module.css`) | Yes | Yes |
| Controls panel labels: Speed, Easing, Tempo, Time, Decay, Reverb, Bands, Ratio, Mode, Feather, plus Shuffle, mute, "Enable Motion" prompt, "Pick an image" | `components/ExperimentFrame.tsx`, `components/experiments/StockCollage/ImagePicker.tsx` | Yes | Yes |
| Navigation drawer titled "Experiments": list grouped by month with a live JUANEMO thumbnail per experiment | `components/Navigation.tsx`, `components/DrawerNav.tsx` | Yes | Yes |
| Drawer section "Special Projects": 4-card auto-rotating carousel | `components/DrawerNav.tsx` + `data/specialProjects.ts` | Yes | Yes |
| Device tilt/gyro, drag and touch handling (shared by experiments) | `lib/useDeviceOrientation.ts`, `lib/gyroUtils.ts`, `lib/ExperimentControlsContext.tsx`, `lib/NavigationContext.tsx` | Yes (behaviour, not copy) | Yes |

### 1b. Experiments (the four entries in `data/experiments.ts`)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| **EXP-04 Stock Collage** — "Four collage techniques using stock photography as raw material." Published "May 2026". 1 section built | `data/experiments.ts`, `components/experiments/StockCollage/` | Yes | Yes |
| **EXP-03 Giant Steps** — "Coltrane Changes on the circle of fifths". Published "March 2026". 4 sections | `data/experiments.ts`, `components/experiments/GiantSteps/` | Yes | Yes |
| **EXP-02 Code Chords** — "Jazz harmony through particle physics". Published "March 2026" in the repo. 7 sections | `data/experiments.ts`, `components/experiments/CollisionChanges/` | Yes | Yes |
| **EXP-01 Generative Typography** — "Per-character variable font drift — the wordmark is never the same twice." Published "March 2025" in the repo. 6 sections | `data/experiments.ts`, `components/experiments/GenerativeType.tsx` | Yes | Yes |

Each entry also carries a long description, and each section carries a name, a hint line, a description, and desktop and mobile instruction lists (all in `data/experiments.ts`, 417 lines).

### 1c. Sections of each experiment

**EXP-01 Generative Typography** (all six in `components/experiments/GenerativeType.tsx` with `lib/generativeAxes.ts`, `lib/moods.ts`, `lib/fitText.ts`, `lib/typographyAudio.ts`)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| A · Generative Drift | `GenerativeType.tsx` | Yes | Yes |
| B · Proximity + Drift | `GenerativeType.tsx` | Yes | Yes |
| C · Mouse-Responsive Axes | `GenerativeType.tsx` | Yes | Yes |
| D · Per-Character Hover | `GenerativeType.tsx` | Yes | Yes |
| E · Expand Entrance | `GenerativeType.tsx` | Yes | Yes |
| F · Axis Breathing | `GenerativeType.tsx` | Yes | Yes |

**EXP-02 Code Chords** (`components/experiments/CollisionChanges/`, shared: `audioEngine.ts`, `chordData.ts`, `useChordProgression.ts`, `useParticlePhysics.ts`, `types.ts`, `CodeChordsSwitch.tsx`)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| A · Collision Changes | `CollisionChanges.tsx` | Yes | Yes |
| B · Piano Split | `PianoSplit.tsx` | Yes | Yes |
| C · Gravity Well | `GravityWell.tsx` | Yes | Yes |
| D · Flock | `Flock.tsx` | Yes | Yes |
| E · Magnets | `Magnets.tsx` | Yes | Yes |
| F · Freeze & Release | `FreezeRelease.tsx` | Yes | Yes |
| G · Rain | `Rain.tsx` | Yes | Yes |
| Chord progression (4 chords: Dm7, G7, Cmaj7, Fmaj7) | `chordData.ts` | Yes (drives sound and orb notes) | Yes |
| Tone.js audio engine | `audioEngine.ts` | Yes | Yes |

**EXP-03 Giant Steps** (`components/experiments/GiantSteps/`, shared: `giantStepsChordData.ts`, `saxEngine.ts`, `useGiantStepsProgression.ts`, `types.ts`, `GiantStepsSwitch.tsx`)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| A · Coltrane Circle | `GiantSteps.tsx` | Yes | Yes |
| B · Three-Body Problem | `ThreeBody.tsx` | Yes | Yes |
| C · Chromatic Bridges | `ChromaticBridges.tsx` | Yes | Yes |
| D · Mirror Symmetry | `MirrorSymmetry.tsx` | Yes | Yes |
| Giant Steps chord data (26 chord entries across the B, G, E♭ key centres) and sax sound engine | `giantStepsChordData.ts`, `saxEngine.ts` | Yes | Yes |
| Chord labels drawn in Georgia italic on the canvas | `GiantSteps.tsx`, `ThreeBody.tsx`, `ChromaticBridges.tsx` | Yes | Yes |

**EXP-04 Stock Collage** (`components/experiments/StockCollage/`)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| A · Exquisite Search (horizontal photo bands blended at the seams; re-roll, reframe, zoom, shuffle, shake on mobile) | `ExquisiteSearch.tsx` (+ `.module.css`) | Yes | Yes |
| Image picker ("Pick an image") | `ImagePicker.tsx` (+ `.module.css`) | Yes | Yes |
| Collage export (save the finished image) | `useCollageExport.ts` | Yes | Yes |
| Audio and shared types | `audioEngine.ts`, `types.ts`, `StockCollageSwitch.tsx` | Yes | Yes |
| Sections B, C, D (Color Bleed, Depth Sandwich, Slice Stack) | Specs only, see §2 | **No — not built** | Specs committed |

### 1d. Projects and "Special Projects"

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| Special Project card: **The State of Creative Jobs** (tag Report; "Annual industry analysis of creative roles and hiring trends."; colour `#2D5A6B`; no link) | `data/specialProjects.ts` | Yes (drawer carousel) | Yes |
| Special Project card: **Redesigning the Brief** (tag Case Study; "How we rebuilt the creative brief process at scale."; `#8B4A3C`; no link) | `data/specialProjects.ts` | Yes (drawer carousel) | Yes |
| Special Project card: **Variable Fonts & The Future of Type** (tag Talk; "Conference talk on generative typography systems."; `#4A6741`; no link) | `data/specialProjects.ts` | Yes (drawer carousel) | Yes |
| Special Project card: **Axis Playground** (tag Tool; "Interactive variable font explorer for designers."; `#6B5A8C`; no link) | `data/specialProjects.ts` | Yes (drawer carousel) | Yes |
| Project entry: **State of Creative Jobs** — dated "March 5, 2025", links to `state-of-creative-jobs.vercel.app`, long description (20 creative job titles, demand, salary, AI automation risk) | `data/projects.ts` | **No** (only `ProjectList.tsx` reads it and no route renders that) | Yes |
| Project entry: **Juanemo** — dated "March 12, 2025", links to `juanemo.vercel.app`, long description (Roboto Flex 13 axes, built with Claude Code) | `data/projects.ts` | **No** | Yes |

### 1e. Images

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| 70 stock photos in 8 categories: nature 10, architecture 10, people 7, abstract 9, texture 9, urban 9, landscape 9, still-life 7. Each has an id, tags, a dominant colour and an aspect ratio | `data/collageImages.ts` | Yes (the raw material of Exquisite Search and the image picker) | Yes (the list); the photos themselves are **not in the repo** |
| Where the photos actually are | `https://images.unsplash.com/photo-<id>` (hot-linked, two sizes) | Yes | **No** — they live on Unsplash. If a photo is removed there, it disappears from the site and from any archive |
| Image files in the repo | `public/` contains **no images**, only fonts | n/a | n/a |

### 1f. Fonts

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| Roboto Flex Variable (13 axes), the wordmark and generative type | `public/fonts/roboto-flex-latin-full.woff2`; also `@fontsource-variable/roboto-flex` (npm) | Yes | Yes (file); npm package is a dependency |
| DM Sans 400 (body and UI) | `public/fonts/dm-sans-latin-400-normal.woff2`; also `@fontsource/dm-sans` (npm) | Yes | Yes |
| DM Sans 500 | `public/fonts/dm-sans-latin-500-normal.woff2`; also `@fontsource/dm-sans` (npm) | Yes | Yes |
| Georgia italic (system font, chord labels on the Giant Steps canvases) | referenced in code, no file | Yes | n/a |

### 1g. In the code, committed, but not rendered on the live site

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| Footer: "juanemo.com", "© 2026 Juan-Carlos Morales", **mailto:hello@juanemo.com**, **LinkedIn linkedin.com/in/jmorales273** | `components/Footer.tsx` | **No** (not imported anywhere) | Yes |
| Project list page component (numbered entries, "View Project →") | `components/ProjectList.tsx` | **No** | Yes |
| Full-screen generative JUANEMO hero (8 s hold, spring easing) | `components/Hero.tsx`, `lib/heroListeners.ts` | **No** (not imported by any route) | Yes |
| Experiment shell wrapper | `components/ExperimentShell.tsx` | **No** | Yes |


---

## 2. Working material not on the site: `Specs/`

60 Markdown files. **44 are committed, 16 are untracked** (bold below). The 3 modified files are also here. `Specs/BACKLOG.md` is the living backlog (last updated May 8, 2026) and says Stock Collage Sections B–D are "SPEC WRITTEN", not built.

**Planning and design system** (23)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| `BACKLOG.md` (2026-05-08, 63 KB) | `Specs/` | No | Yes |
| `DESIGN_SYSTEM.md` (2026-03-19, 20 KB) | `Specs/` | No | Yes |
| `GOALS.md` (2026-03-17, 7 KB) | `Specs/` | No | Yes |
| `PHASE_1.md` (2026-03-17, 11 KB) | `Specs/` | No | Yes |
| `PHASE_2.md` (2026-03-17, 12 KB) | `Specs/` | No | Yes |
| `PHASE_3.md` (2026-03-18, 7 KB) | `Specs/` | No | Yes |
| `PHASE_4.md` (2026-03-18, 4 KB) | `Specs/` | No | Yes |
| `PHASE_5.md` (2026-03-17, 7 KB) | `Specs/` | No | Yes |
| `PHASE_A.md` (2026-03-19, 10 KB) | `Specs/` | No | Yes |
| `PHASE_B.md` (2026-03-19, 10 KB) | `Specs/` | No | Yes |
| `PHASE_C.md` (2026-03-19, 13 KB) | `Specs/` | No | Yes |
| `PHASE_D_EXPERIMENT_FRAME.md` (2026-03-19, 25 KB) | `Specs/` | No | Yes |
| `PHASE_F_DRAWER_NAV.md` (2026-03-20, 23 KB) | `Specs/` | No | Yes |
| `PHASE_G_BUILDER_PROMPT.md` (2026-03-20, 7 KB) | `Specs/` | No | Yes |
| `PHASE_G_SETTINGS_PANEL.md` (2026-03-20, 23 KB) | `Specs/` | No | Yes |
| `PHASE_HERO_V2.md` (2026-03-18, 13 KB) | `Specs/` | No | Yes |
| `PHASE_HERO_V3.md` (2026-03-18, 11 KB) | `Specs/` | No | Yes |
| `PHASE_H_BUILDER_PROMPT.md` (2026-03-20, 9 KB) | `Specs/` | No | Yes |
| `PHASE_H_MOBILE_INTERACTION.md` (2026-03-20, 20 KB) | `Specs/` | No | Yes |
| `PRD.md` (2026-03-19, 8 KB) | `Specs/` | No | Yes |
| `SCRUMMASTER.md` (2026-03-19, 7 KB) | `Specs/` | No | Yes |
| `SPRINT_PLAN.md` (2026-03-21, 18 KB) | `Specs/` | No | Yes |
| `TRD.md` (2026-03-19, 22 KB) | `Specs/` | No | Yes |

**EXP-01 Generative Typography** (5)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| `EXP01_UPGRADE.md` (2026-03-22, 20 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP01_UPGRADE_BUILDER_PROMPT.md` (2026-03-21, 23 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `GYRO_UPGRADE.md` (2026-04-02, 6 KB) | `Specs/` | No | Yes |
| `GYRO_UPGRADE_EXP01_EXP03A_BUILDER_PROMPT.md` (2026-04-02, 9 KB) | `Specs/` | No | Yes |
| `GYRO_UPGRADE_EXP02_BUILDER_PROMPT.md` (2026-04-02, 10 KB) | `Specs/` | No | Yes |

**EXP-02 Code Chords** (18)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| `EXP02_BUILDER_PROMPT.md` (2026-03-20, 9 KB) | `Specs/` | No | Yes |
| `EXP02_COLLISION_CHANGES.md` (2026-05-08, 29 KB) | `Specs/` | No | **Modified, uncommitted** |
| `EXP02_FLOCK.md` (2026-03-21, 16 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP02_FLOCK_BUILDER_PROMPT.md` (2026-03-20, 13 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP02_FREEZE_RELEASE.md` (2026-05-08, 20 KB) | `Specs/` | No | **Modified, uncommitted** |
| `EXP02_FREEZE_RELEASE_BUILDER_PROMPT.md` (2026-03-21, 16 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP02_GRAVITY_WELL.md` (2026-03-20, 15 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP02_GRAVITY_WELL_BUILDER_PROMPT.md` (2026-03-20, 12 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP02_MAGNETS.md` (2026-03-21, 18 KB) | `Specs/` | No | Yes |
| `EXP02_MAGNETS_BUILDER_PROMPT.md` (2026-03-21, 12 KB) | `Specs/` | No | Yes |
| `EXP02_PIANO_SPLIT.md` (2026-03-20, 23 KB) | `Specs/` | No | Yes |
| `EXP02_PIANO_SPLIT_BUILDER_PROMPT.md` (2026-03-20, 15 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP02_RAIN.md` (2026-03-22, 17 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP02_RAIN_BUILDER_PROMPT.md` (2026-03-21, 12 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP02_SECTIONS_BF.md` (2026-03-20, 27 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP02_SECTIONS_BF_BUILDER_PROMPT.md` (2026-03-20, 7 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `EXP02_TWEAKS_A.md` (2026-03-20, 20 KB) | `Specs/` | No | Yes |
| `EXP02_TWEAKS_A_BUILDER_PROMPT.md` (2026-03-20, 7 KB) | `Specs/` | No | **NO — untracked, exists only here** |

**EXP-03 Giant Steps** (5)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| `EXP03_CHROMATIC_BRIDGES_BUILDER_PROMPT.md` (2026-04-02, 21 KB) | `Specs/` | No | Yes |
| `EXP03_COLTRANE_CIRCLE_BUILDER_PROMPT.md` (2026-03-22, 31 KB) | `Specs/` | No | Yes |
| `EXP03_GIANT_STEPS.md` (2026-03-22, 37 KB) | `Specs/` | No | Yes |
| `EXP03_MIRROR_SYMMETRY_BUILDER_PROMPT.md` (2026-04-02, 20 KB) | `Specs/` | No | Yes |
| `EXP03_THREE_BODY_BUILDER_PROMPT.md` (2026-03-23, 23 KB) | `Specs/` | No | Yes |

**EXP-04 Stock Collage** (4)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| `STOCK_COLLAGE_COLOR_BLEED_BUILDER_PROMPT.md` (2026-05-08, 11 KB) | `Specs/` | No | Yes |
| `STOCK_COLLAGE_DEPTH_SANDWICH_BUILDER_PROMPT.md` (2026-05-08, 12 KB) | `Specs/` | No | Yes |
| `STOCK_COLLAGE_EXQUISITE_SEARCH_BUILDER_PROMPT.md` (2026-05-14, 44 KB) | `Specs/` | No | Yes |
| `STOCK_COLLAGE_SLICE_STACK_BUILDER_PROMPT.md` (2026-05-08, 10 KB) | `Specs/` | No | Yes |

**Cross-cutting** (5)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| `MOBILE_FIRST_PLAYBOOK.md` (2026-03-21, 21 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `NOTE_DURATION_BACKPORT_BUILDER_PROMPT.md` (2026-05-08, 5 KB) | `Specs/` | No | Yes |
| `PAGINATION_OVERFLOW.md` (2026-04-02, 10 KB) | `Specs/` | No | Yes |
| `SECTION_DEEP_LINKING.md` (2026-03-20, 5 KB) | `Specs/` | No | **NO — untracked, exists only here** |
| `SECTION_DEEP_LINKING_BUILDER_PROMPT.md` (2026-03-20, 5 KB) | `Specs/` | No | **NO — untracked, exists only here** |

## 3. Working material not on the site: `prototypes/` and loose HTML at the root

`prototypes/` holds 23 HTML files: 17 committed, 6 untracked. The root has 3 loose HTML files, all untracked.

**`prototypes/`**

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| `drawer-nav-v2.html` (2026-03-19, 24 KB) | `prototypes/` | No | Yes |
| `drawer-nav.html` (2026-03-19, 25 KB) | `prototypes/` | No | Yes |
| `experiment-frame.html` (2026-03-19, 18 KB) | `prototypes/` | No | Yes |
| `experiment-ideas-r2.html` (2026-03-20, 45 KB) | `prototypes/` | No | **NO — untracked, exists only here** |
| `experiment-ideas-r3.html` (2026-03-20, 53 KB) | `prototypes/` | No | **NO — untracked, exists only here** |
| `experiment-ideas-r4.html` (2026-03-20, 45 KB) | `prototypes/` | No | **NO — untracked, exists only here** |
| `experiment-ideas-r5.html` (2026-03-20, 50 KB) | `prototypes/` | No | **NO — untracked, exists only here** |
| `experiment-ideas-r6.html` (2026-03-20, 39 KB) | `prototypes/` | No | **NO — untracked, exists only here** |
| `experiment-ideas.html` (2026-03-20, 38 KB) | `prototypes/` | No | **NO — untracked, exists only here** |
| `hero-effects.html` (2026-03-18, 17 KB) | `prototypes/` | No | Yes |
| `hero-generative-chars.html` (2026-03-18, 15 KB) | `prototypes/` | No | Yes |
| `hero-generative-fitted.html` (2026-03-18, 13 KB) | `prototypes/` | No | Yes |
| `hero-generative-kerned.html` (2026-03-18, 18 KB) | `prototypes/` | No | Yes |
| `hero-generative-natural.html` (2026-03-18, 14 KB) | `prototypes/` | No | Yes |
| `hero-generative-pause.html` (2026-03-18, 11 KB) | `prototypes/` | No | Yes |
| `hero-generative-scaled.html` (2026-03-18, 17 KB) | `prototypes/` | No | Yes |
| `hero-with-logo.html` (2026-03-18, 12 KB) | `prototypes/` | No | Yes |
| `settings-panel-v2.html` (2026-03-20, 28 KB) | `prototypes/` | No | Yes |
| `settings-panel-v3.html` (2026-03-20, 27 KB) | `prototypes/` | No | Yes |
| `settings-panel.html` (2026-03-20, 28 KB) | `prototypes/` | No | Yes |
| `zoom-nav-v2.html` (2026-03-19, 17 KB) | `prototypes/` | No | Yes |
| `zoom-nav-v3.html` (2026-03-19, 19 KB) | `prototypes/` | No | Yes |
| `zoom-nav.html` (2026-03-19, 15 KB) | `prototypes/` | No | Yes |

**Loose HTML at the repo root** (all untracked)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| `experiment-ideas.html` (2026-03-20, 38 KB) | `(repo root)` | No | **NO — untracked, exists only here** |
| `giant-steps-ideas.html` (2026-03-20, 20 KB) | `(repo root)` | No | **NO — untracked, exists only here** |
| `mobile-playbook.html` (2026-03-21, 68 KB) | `(repo root)` | No | **NO — untracked, exists only here** |

Notes: `experiment-ideas.html` at the root and `prototypes/experiment-ideas.html` have almost the same size but are **not identical** (they first differ at byte 3783), so they are two versions. Neither is on the live site. `mobile-playbook.html` appears to be the HTML version of the untracked `Specs/MOBILE_FIRST_PLAYBOOK.md`.

---

## 4. Git status: what exists only on this computer

Read from the local clone with `git status`, `git stash list`, `git worktree list` and `git log <branch> --not --remotes`. No fetch was run.

### 4a. Modified, uncommitted (3)

| Item | Where it lives | What changed | On the live site? | Committed? |
|---|---|---|---|---|
| `.claude/launch.json` | `.claude/` | Dev-server command changed from `npm run dev` to `/opt/homebrew/bin/npx next dev` with a fixed PATH and `autoPort: true`. Looks specific to this Mac | No | **Modified, uncommitted** |
| `Specs/EXP02_COLLISION_CHANGES.md` | `Specs/` | Status line changed from "IN PROGRESS" to "COMPLETE ✅ (deployed 2026-03-19)" | No | **Modified, uncommitted** |
| `Specs/EXP02_FREEZE_RELEASE.md` | `Specs/` | Status set to DONE; interaction rewritten from click-toggle to press-and-hold; mute now also silences the metronome; deviation rows 11–12 and a change-log row added (31 lines changed). This is real post-ship documentation | No | **Modified, uncommitted** |

### 4b. Untracked (27 entries, 40 files) — these exist nowhere else

| Group | Count | Files | Notes |
|---|---|---|---|
| Specs | 16 | Listed in §2 (bold rows) | Covers EXP-01 upgrade, EXP-02 Flock, Gravity Well, Rain, Sections B–F, Tweaks A, Freeze Release builder prompt, Piano Split builder prompt, Mobile-First Playbook, Section Deep Linking. The brief expected about 11; there are 16 |
| Root HTML | 3 | `experiment-ideas.html`, `giant-steps-ideas.html`, `mobile-playbook.html` | See §3 |
| Prototypes | 6 | `prototypes/experiment-ideas.html` and `-r2` to `-r6` | See §3 |
| `idea-kit/` | 14 | The concept bundle for the redesign (manifest, handoff, 5 payload files, 7 delegate files including this brief) | Written today by the Thinker. Not on GitHub |
| `.claude/settings.local.json` | 1 | Local Claude Code permissions (2.5 KB, 40 lines) | Machine-local. I did not open it. It is probably not meant for the repo |

### 4c. Other things I checked

| Check | Result |
|---|---|
| `main` vs `origin/main` (local copies) | 0 ahead, 0 behind. Could be stale, because I did not fetch |
| Local branches | `main`, `claude/adoring-raman-1b96b2`, `claude/naughty-noyce-7b8c93`, `claude/sharp-wescoff-4ff254` |
| Commits that are on a local branch but on no remote branch | **None** on any of the four, as far as the local copies of remote branches show |
| Stashes | None |
| Extra worktrees | None (`.claude/worktrees/` is an empty folder) |
| Ignored but present | `node_modules/`, `.next/`, `*.tsbuildinfo`, `next-env.d.ts`, `.DS_Store`. All rebuildable, none are content |

**Commands for you to run yourself** (they need your GitHub sign-in, so I did not run them):

```
cd /Users/jcmorales/juanemo
git fetch origin
git rev-list --left-right --count main...origin/main
git log --oneline origin/main -3
```

The first line refreshes the remote copies. The second shows `<ahead> <behind>`. If it is not `0 0`, the picture in §4c needs re-checking before anything is archived.

---

## 5. Possible sample or placeholder content (flagged, not decided)

Nemo decides on each of these. "Confidence" is how sure I am that it was not meant as final real content.

| # | Item | Where | What I saw | Why I think so | Confidence |
|---|---|---|---|---|---|
| 1 | The 4 "Special Projects" cards, and the whole carousel | `data/specialProjects.ts`, shown in `DrawerNav.tsx`, **live** | Tags Report / Case Study / Talk / Tool. One-line descriptions. A flat colour as the "image". **No link on any of the four** | "Redesigning the Brief", "Variable Fonts & The Future of Type" and "Axis Playground" appear nowhere in `Specs/`, `prototypes/`, `idea-kit/` or the root HTML except `Specs/PHASE_F_DRAWER_NAV.md` and the two drawer-nav prototypes, which is where the drawer was designed. That suggests they were demo content for the carousel. "How we rebuilt the creative brief process at scale" is also written in a "we" voice that does not match the rest of the site | High for 2, 3 and 4. Medium for 1 |
| 2 | "The State of Creative Jobs", Special Project card | `data/specialProjects.ts` | Described as an "Annual industry analysis" (Report) with no link. The real project entry in `data/projects.ts` describes an interactive research tool and links to `state-of-creative-jobs.vercel.app` | The two descriptions disagree about what it is, and the card has no link | Medium |
| 3 | Stock Collage descriptions | `data/experiments.ts`, entry `stock-collage` | The experiment says "Four collage techniques" and "compose three horizontal bands one at a time, then unfold them". Only Section A is built, and Section A's own text says the bands unfold automatically | The copy describes the plan in the specs (Color Bleed, Depth Sandwich, Slice Stack are "SPEC WRITTEN") more than what shipped | Medium |
| 4 | Years "2025" on dates | `data/projects.ts` (Mar 5 and Mar 12, 2025); `data/experiments.ts` (EXP-01 "March 2025") | The repo's first commit is Mar 17, 2026, and EXP-02 and EXP-03 say "March 2026" | A 2025 date predates the repo by a year, so it may be a typo for 2026. It could also be a real earlier date. Your handoff says State of Creative Jobs has been in progress "since March" | Medium |
| 5 | Favicon | `app/icon.svg` | A plain "J" in the system font on a dark square | Does not use the Roboto Flex wordmark the rest of the site is built on, so it may be a stand-in | Low |
| 6 | Meta description | `app/layout.tsx` | "Creative experiments by Juan-Carlos Morales — built with Claude Code." | Real text, not a placeholder. Listed only because the new direction says "not an AI site" and this line says otherwise | n/a (not a placeholder) |

Checked and **not** flagged: the 70 stock photos are real third-party Unsplash images used on purpose as collage material, not stand-ins. The section names, descriptions and instructions for all four experiments match components that exist. The `projects.ts` entries have real links.

---

## 6. Archive options

All three assume the same first step, because it protects the 27 untracked entries and the 3 modified files whichever option is chosen: put them on a branch and tag the current `main`. I have not done either. You decide the names and run the commands.

**Option A — Tag and branch snapshot, plus an `/archive` route that keeps the experiments running (recommended).**
Step 0: commit the loose material to a branch such as `archive/pre-redesign` and tag the current `main` (for example `v1-final`). Then the redesign carries the four experiments (components, `data/experiments.ts`, the audio and physics libraries) under `/archive/<slug>`, with old `/experiments/<slug>` addresses redirecting there, and the Specs and prototypes kept in an `archive/` folder or on the snapshot branch. *Trade-off:* every experiment keeps running at a stable address and nothing visitors can see today is lost, which is what "nothing is lost" and "the experiments are archived, not deleted" ask for. The cost is that the new site carries about 14,000 lines of experiment code plus Tone.js, and the experiments' styles (`app/globals.css`, drawer, frame) must be scoped so they do not fight a new, quieter black-and-white design.

**Option B — Freeze the current site as its own deployment.**
Do Step 0, then deploy the tag as a separate project (for example a `v1` subdomain or its own `.vercel.app` address) and have the new site link to it. *Trade-off:* the experiments are untouched and the new repo starts clean, with no style conflicts. The cost is two deployments to keep alive, two sets of dependencies to keep patched, and visitors leaving the main site to see the work. Old `/experiments/<slug>` links need redirects set up at Vercel or the domain, and the page still depends on Unsplash for its photos either way.

**Option C — Git-only archive.**
Do Step 0 and stop: branch, tag, and move `Specs/`, `prototypes/` and the loose HTML into an `archive/` folder (or a separate repo). The experiments can still be run locally with `npm run dev`, but visitors can no longer open them. *Trade-off:* cheapest and safest for the files, and it meets "not deleted" literally. It does not keep the experiments running, so anyone with a link to one hits a dead page, and it does not preserve the live behaviour that people see today.

**Recommendation: A.** It is the only option that keeps both the files and the running experiments without a second deployment, and Step 0 makes it safe to start. If the style conflicts turn out to cost more than expected, B is the fallback and needs nothing beyond what A has already done.

Whichever option is chosen, two items need a decision first: the 70 Unsplash photos are hot-linked and not stored in the repo (§1e), and the contact details in `Footer.tsx` exist only in code that does not render (§1g).

---

## 7. Questions for Nemo

1. **Save the loose material first?** May I assume the 3 modified and 27 untracked entries should go onto an archive branch, and that you will run the commit, tag and push yourself? Should `idea-kit/` go in with them, and should `.claude/settings.local.json` stay out?
2. **`.claude/launch.json`:** keep the Mac-specific change (`/opt/homebrew/bin/npx`), or revert it?
3. **Special Projects cards:** are any of the four real (a real talk, case study or tool with a link), or were they all demo content for the drawer? Same question for the "Report" card for State of Creative Jobs.
4. **Dates:** are "March 2025" (EXP-01, and both entries in `projects.ts`) correct, or should they be 2026? Separately, my fetch of the live site showed Code Chords as "March 2025" while `main` says "March 2026". Is Vercel deploying `main`, or an older build?
5. **Photos:** should the archive download and keep the 70 Unsplash images, after a check of their licence and credit terms?
6. **Contact details:** is `hello@juanemo.com` and the LinkedIn link in `Footer.tsx` still what you want visitors to use, given that a lead now lands with you personally?
7. **Stock Collage Sections B–D** (Color Bleed, Depth Sandwich, Slice Stack): archive as unbuilt specs, or build first?
8. **Archive scope:** keep all 60 specs and 23 prototypes as they are, or only the specs?
9. **Old links:** do any outside pages (LinkedIn, client decks) point at `/experiments/<slug>`? If so those addresses must keep working.

---

## Appendix: `idea-kit/` files (all untracked)

| Item | Where it lives | On the live site? | Committed? |
|---|---|---|---|
| `D1-content-inventory.md` (2026-12-07, 2 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `D2-reference-teardown.md` (2026-12-07, 2 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `D3-voice-research.md` (2026-12-07, 2 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `D4-discovery-wiring.md` (2026-12-07, 2 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `D5-marketing-kit.md` (2026-12-07, 2 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `DISPATCH.md` (2026-12-07, 5 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `README.md` (2026-12-07, 1 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `handoff.md` (2026-12-07, 3 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `manifest.md` (2026-12-07, 3 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `01-concept.md` (2026-12-07, 2 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `02-audience.md` (2026-12-07, 3 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `03-validation.md` (2026-12-07, 3 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `04-editorial-model.md` (2026-12-07, 3 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
| `05-business-model.md` (2026-12-07, 2 KB) | `idea-kit/` | No | **NO — untracked, exists only here** |
