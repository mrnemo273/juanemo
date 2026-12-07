# Builder Prompt — Section Deep Linking (Hash-Based)

## What You're Building

Add hash-based URL persistence for experiment sections. When a user is on Section B of Code Chords, the URL should read `/experiments/code-chords#B`. Refreshing should return to Section B. Sharing that URL should open Section B directly.

**One file changes:** `components/ExperimentFrame.tsx`

Nothing else needs to change. The route structure, `page.tsx`, and `data/experiments.ts` are untouched.

---

## Context: How Sections Work Now

`ExperimentFrame` manages `activeSection` via `useState(0)`. The `sectionLetters` array (derived from `configs` or `sections` props) maps indexes to letters. Clicking a pagination tile calls `handleSectionChange(i)` which runs a 3-phase transition: fadeOut (100ms) → loader (350ms) → fadeIn (100ms). The actual `setActiveSection(i)` happens at the fadeOut → loader boundary.

There is currently zero URL awareness — no hash, no query params, no router calls.

---

## Implementation

### 1. Read hash on mount

Add a `useEffect` with an empty dependency array. Read `window.location.hash`, strip the `#`, uppercase it, and find its index in `sectionLetters`. If found and not index 0, call `handleSectionChange(index)` to trigger the transition. If not found, do nothing (stay on A).

```typescript
// Read hash on mount — restore section from URL
useEffect(() => {
  if (sectionLetters.length <= 1) return;
  const hash = window.location.hash.slice(1).toUpperCase();
  if (!hash) return;
  const index = sectionLetters.indexOf(hash);
  if (index > 0) {
    // Skip the transition on initial load — jump directly
    setActiveSection(index);
  }
}, []); // eslint-disable-line react-hooks/exhaustive-deps
```

**Important:** On mount, skip the fade transition — just `setActiveSection(index)` directly. The user hasn't seen Section A yet, so fading from it would feel like a glitch. The transition is only for when you're already viewing a section and switch.

### 2. Write hash on section change

Add a `useEffect` that watches `activeSection` and `sectionLetters`. When `activeSection` changes, update the hash via `replaceState`.

```typescript
// Sync hash to URL when active section changes
useEffect(() => {
  if (sectionLetters.length <= 1) return;
  if (typeof window === 'undefined') return;
  const letter = sectionLetters[activeSection];
  if (activeSection === 0) {
    // Section A = clean URL, no hash
    window.history.replaceState(null, '', window.location.pathname + window.location.search);
  } else {
    window.history.replaceState(null, '', `#${letter}`);
  }
}, [activeSection, sectionLetters]);
```

Use `replaceState`, not `pushState`. We do NOT want every section tap to create a history entry. The user expects Back to leave the experiment page, not undo their last section click.

### 3. Listen for popstate

Add a `useEffect` for the `popstate` event. This fires if the user hits Back/Forward after manual URL edits or navigation from external links.

```typescript
// Handle browser back/forward
useEffect(() => {
  if (sectionLetters.length <= 1) return;
  const onPopState = () => {
    const hash = window.location.hash.slice(1).toUpperCase();
    const index = hash ? sectionLetters.indexOf(hash) : 0;
    const resolved = index >= 0 ? index : 0;
    if (resolved !== activeSection) {
      handleSectionChange(resolved);
    }
  };
  window.addEventListener('popstate', onPopState);
  return () => window.removeEventListener('popstate', onPopState);
}, [activeSection, sectionLetters, handleSectionChange]);
```

### 4. Guard for single-section experiments

All three effects above have `if (sectionLetters.length <= 1) return;` at the top. This makes the feature completely inert for experiments with only one section.

---

## Build Order

1. Add the hash-write effect (S.2) — you can test this immediately by clicking tiles and watching the URL
2. Add the hash-read effect (S.1) — refresh the page and confirm it restores the section
3. Add the popstate listener (S.3) — test with manual URL edits and Back button
4. Test single-section experiments still work (no hash appears)

---

## What NOT to Do

- Do NOT use `pushState`. Every section tap would become a history entry and Back would cycle through sections instead of leaving the page.
- Do NOT use `useSearchParams` or `useRouter` from Next.js — this is pure browser hash, no router involvement needed.
- Do NOT add the hash to `<Link>` components elsewhere in the app. The hash is written by ExperimentFrame, not by navigation links.
- Do NOT play the fade transition on mount when restoring from hash. Jump directly to the section.
- Do NOT change the route structure or `page.tsx`.

---

## Acceptance Criteria

1. `/experiments/code-chords#B` loads Section B on mount (no transition flicker)
2. Clicking tile B updates URL to `…#B`
3. Clicking tile A clears hash (clean URL)
4. Refresh on Section B stays on Section B
5. `#b` (lowercase) resolves to Section B
6. `#Z` (invalid) defaults to Section A
7. Back button leaves the experiment (not section-by-section)
8. Works for EXP-01 (6 sections) and EXP-02 (2 sections)
9. Single-section experiments show no hash behavior
10. No new dependencies, no new files
