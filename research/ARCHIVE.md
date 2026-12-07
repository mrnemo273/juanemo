# Juanemo v1 — archive

The original Juanemo site: four full-screen interactive experiments built with Claude Code (Mar–May 2026). Archived Dec 7, 2026 ahead of the redesign. Not live. Kept so the experiments can be reopened and reworked.

## Run it

```
npm install
npm run dev
```

Open `http://localhost:3000`. `/` redirects to the newest experiment. Each experiment is at `/experiments/<slug>`.

## The experiments

| # | Slug | Name | Sections | Code |
|---|---|---|---|---|
| 01 | `generative-type` | Generative Typography | A Generative Drift, B Proximity + Drift, C Mouse-Responsive Axes, D Per-Character Hover, E Expand Entrance, F Axis Breathing | `components/experiments/GenerativeType.tsx` |
| 02 | `code-chords` | Code Chords | A Collision Changes, B Piano Split, C Gravity Well, D Flock, E Magnets, F Freeze & Release, G Rain | `components/experiments/CollisionChanges/` |
| 03 | `giant-steps` | Giant Steps | A Coltrane Circle, B Three-Body Problem, C Chromatic Bridges, D Mirror Symmetry | `components/experiments/GiantSteps/` |
| 04 | `stock-collage` | Stock Collage | A Exquisite Search (B–D specced, never built) | `components/experiments/StockCollage/` |

Titles, descriptions, hints and instructions for every section: `data/experiments.ts`.

## Where things are

- `components/ExperimentFrame.tsx` — the frame around every experiment (controls, section tabs, settings)
- `components/DrawerNav.tsx` — navigation drawer, including the four "Special Projects" cards (`data/specialProjects.ts`, possibly demo content)
- `lib/` — variable-font axes, gyro/tilt, shared state
- `data/collageImages.ts` — 70 Unsplash photos for Stock Collage. **Hot-linked, not stored here.** If Unsplash removes one, that photo breaks.
- `data/projects.ts`, `components/Footer.tsx`, `components/Hero.tsx`, `components/ProjectList.tsx` — committed but never shown on the live site
- `public/fonts/` — Roboto Flex Variable, DM Sans 400 and 500
- `Specs/` — 60 specs and builder prompts. Start with `BACKLOG.md`. Stock Collage B–D are specs only.
- `prototypes/` — 23 early HTML prototypes (hero, drawer, settings panel, experiment ideas)
- `experiment-ideas.html`, `giant-steps-ideas.html`, `mobile-playbook.html` — loose idea and playbook pages
- `idea-kit/` — the Dec 2026 concept bundle for the redesign
- `research/D1-content-inventory.md` — the full inventory of everything above

## Return to the live version

The tag `v1-final` marks `main` exactly as it was when archived.
