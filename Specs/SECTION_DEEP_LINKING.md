# Section Deep Linking — Hash-Based URL Persistence

**Status:** 🔲 TODO
**Scope:** All multi-section experiments (EXP-01 Generative Type, EXP-02 Code Chords, future experiments)
**Touches:** `components/ExperimentFrame.tsx`
**Does NOT touch:** `app/experiments/[slug]/page.tsx`, routing structure, `data/experiments.ts`

---

## Problem

Section state (`activeSection`) lives in React `useState(0)` inside `ExperimentFrame`. When a user navigates to Section B (or any non-A section) and refreshes the browser, they land back on Section A. There's no way to bookmark or share a link to a specific section. This is frustrating — especially now that experiments have 2–7 sections.

## Solution

Use the URL hash (`#B`, `#C`, etc.) to persist the active section. The hash is read on mount to set the initial section, updated on every section change, and listened to for browser back/forward navigation.

**URL pattern:** `/experiments/code-chords#B`

Why hash over query string or route segment:
- No server-side changes — hash is never sent to the server
- No routing restructure — `[slug]/page.tsx` stays as-is
- `replaceState` keeps the URL clean without polluting browser history on every section tap
- Natural fit for in-page navigation (sections are views within one experiment, not separate pages)

---

## Spec

### S.1 — Read hash on mount

On first render, read `window.location.hash`. If the hash (minus the `#`) matches a letter in `sectionLetters`, set `activeSection` to that index. Otherwise default to `0` (Section A).

**Rules:**
- Case-insensitive match — `#b` and `#B` both resolve to Section B
- Invalid or empty hash → Section A (index 0)
- Hash that doesn't match any section letter → Section A (no error, no redirect)
- This runs once on mount (empty dependency array), inside a `useEffect` so it's client-only

### S.2 — Write hash on section change

When `activeSection` updates (whether from user clicking a pagination tile, or from the mount-time hash read triggering a transition), update the URL hash using `window.history.replaceState`.

**Rules:**
- Use `replaceState`, NOT `pushState` — tapping between sections should not create a history entry per tap. The user expects Back to leave the experiment, not walk backwards through every section they visited.
- Format: `#` + the section letter (uppercase). Example: `#B`
- Section A (index 0): clear the hash entirely — the canonical URL for Section A has no hash. Use `replaceState(null, '', window.location.pathname)` to get a clean URL.
- Update happens AFTER the transition completes (when `activeSection` state actually changes), not when the fade-out starts.

### S.3 — Listen for `popstate` (browser back/forward)

Although we use `replaceState` for normal section changes (so tapping tiles doesn't create history entries), there's one scenario where hash navigation matters: if the user manually edits the URL or arrives via a shared link and then hits Back. Add a `popstate` listener.

**Rules:**
- On `popstate`, read the current hash and resolve to a section index (same logic as S.1)
- If the resolved section differs from `activeSection`, trigger `handleSectionChange` (with the full fade transition)
- Clean up the listener on unmount

### S.4 — No hash for single-section experiments

If `sectionLetters.length <= 1`, skip all hash logic. No hash reading, no hash writing, no listener. The feature is inert for experiments with only one section.

---

## Edge Cases

| Scenario | Behavior |
|---|---|
| `/experiments/code-chords#Z` (invalid letter) | Ignored — loads Section A |
| `/experiments/code-chords#b` (lowercase) | Resolves to Section B (case-insensitive) |
| `/experiments/code-chords#` (empty hash) | Loads Section A |
| User taps A → B → C → hits Back | Back leaves the experiment entirely (replaceState, not pushState) |
| Shared link `/experiments/code-chords#B` | Opens directly on Section B with full transition |
| User on Section B, opens settings panel, refreshes | Returns to Section B (hash persists through refresh) |
| Single-section experiment with `#B` in URL | Hash ignored — loads the only section |

---

## Acceptance Criteria

1. Navigating to `/experiments/code-chords#B` loads Section B on mount
2. Clicking pagination tile B updates the URL to `…#B` without a page reload
3. Clicking pagination tile A clears the hash (clean URL)
4. Browser refresh on Section B stays on Section B
5. Case-insensitive hash matching (`#b` = `#B`)
6. Invalid hash values silently default to Section A
7. Back button leaves the experiment (does not cycle through visited sections)
8. Works for both EXP-01 (Generative Type, 6 sections) and EXP-02 (Code Chords, currently 2 sections)
9. Single-section experiments are unaffected (no hash logic runs)
10. The 3-phase transition (fadeOut → loader → fadeIn) still plays when arriving via hash on mount

---

## Builder Notes

*(To be populated by the builder after implementation.)*
