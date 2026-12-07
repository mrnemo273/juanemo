# D1 — Content inventory and archive plan

**Project:** `/Users/jcmorales/juanemo` · **Output:** `research/D1-content-inventory.md` · **Read-only on everything else.**

## Why
The site is being redesigned from scratch. Nemo's rule: nothing on the current site is lost. Before anyone builds, we need a complete list of what exists.

## Do
1. Read `idea-kit/manifest.md` and `idea-kit/handoff.md`.
2. List every piece of content the live site shows: each experiment and its sections (`data/experiments.ts`, `components/experiments/`), projects (`data/projects.ts`, `data/specialProjects.ts`), images (`data/collageImages.ts`, `public/`), fonts, and site copy in `app/`.
3. List the working material that is not on the site: everything in `Specs/`, `prototypes/`, and the loose HTML files at the root.
4. Run `git status` and list every modified and untracked file. On Dec 7, 2026 there were 3 modified files and about 11 untracked specs. These exist nowhere else — mark them clearly.
5. Flag anything in the data files that looks like sample or placeholder content rather than real work, and say why you think so. Do not decide; Nemo decides.
6. Propose two or three ways to archive (for example: a tagged snapshot plus an `/archive` route that keeps the experiments running). One paragraph each, with the trade-off. Recommend one.

## Do not
- Do not commit, push, fetch, move or delete anything. If a git command needs credentials, write the exact command in the report for Nemo to run himself.
- Do not judge the quality of the work.

## Output format
A table per section (item · where it lives · on the live site? · committed?), then the archive options, then a short list of questions for Nemo.
