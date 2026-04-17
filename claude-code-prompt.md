# Build a personal interview-prep flashcards app with full SM-2 algorithm

## Context

I'm an engineering manager preparing for technical and behavioral job interviews in English (non-native speaker). I have a collection of 75 vocabulary cards covering interview-specific English: power verbs, STAR-method phrases, system design terminology, transition phrases, and business nouns.

I need a **single self-contained HTML file** that runs my flashcards with proper spaced repetition. It will be hosted on GitHub Pages (one static HTML file served at the repo root).

**Goal: this is my personal long-term tool. Not a prototype, not a demo — build it to last.** I'll use it daily for months, add cards over time, and iterate on features. Build it maintainable.

## Hard constraints

- **One `index.html` file.** All CSS and JavaScript inline. No build step, no npm, no bundler.
- **No backend.** All state in `localStorage`.
- **No external dependencies.** No CDN libraries, no React, no Vue. Vanilla JS, vanilla CSS. Exception allowed only if strongly justified.
- **Works offline** once loaded (no fetch calls at runtime).
- **All UI text in English.** The app is for English-language practice; zero Russian in the interface.
- **Mobile-friendly.** I'll use it on iPhone in Safari. Touch targets ≥44px, responsive layout.

## Algorithm: full SM-2 (not "lite")

Implement the canonical Anki-style SM-2 with **learning steps**, **graduation**, **relearning**, and **proper ease factor updates**. No shortcuts.

### Card states

Every card has a `state` field, one of: `new`, `learning`, `review`, `relearning`.

- **new** — never seen. Appears in "new" queue.
- **learning** — being introduced, cycling through short learning steps before first graduation.
- **review** — graduated. Uses full SM-2 interval/EF calculations.
- **relearning** — was in review, failed (Again), cycling through short relearning steps before returning to review.

### Card fields

Each card stores:
```
{
  id: number,
  term: string,
  definition: string,
  example: string,
  tags: string[],
  state: "new" | "learning" | "review" | "relearning",
  ef: number,              // ease factor, default 2.5, min 1.3
  interval: number,        // current interval in days (for review state)
  reps: number,            // successful review-state reps
  lapses: number,          // count of times card lapsed from review
  stepIndex: number,       // current position in learning/relearning steps
  due: number,             // timestamp (ms) when card is next due
  createdAt: number,
  lastReviewedAt: number | null
}
```

### Learning steps (new → review)

When a card is `new` and first reviewed, it enters `learning` state.

**Learning steps: [1 minute, 10 minutes].**

- Press **Again** on a learning card → reset to step 0, due in 1 minute.
- Press **Hard** on a learning card → stay on current step, due in 1 minute (or same step interval).
- Press **Good** on a learning card → advance to next step. If past last step, graduate to `review`.
- Press **Easy** on a learning card → skip remaining steps, graduate immediately to `review`.

**Graduation:**
- Graduate via Good → `interval = 1 day`, `ef = 2.5`, state → `review`.
- Graduate via Easy → `interval = 4 days`, `ef = 2.5`, state → `review`.

### Review state (the core SM-2 loop)

For cards in `review` state, apply the canonical SM-2 on each answer. Map button presses to SM-2 quality score `q`:

- **Again** → `q = 0`
- **Hard** → `q = 3`
- **Good** → `q = 4`
- **Easy** → `q = 5`

**Ease factor update (applies when `q >= 3`):**

```
EF' = EF + (0.1 − (5 − q) · (0.08 + (5 − q) · 0.02))
EF' = max(1.3, EF')
```

When `q < 3` (Again) — EF is NOT updated here; lapse handling below is separate.

**Interval update when `q >= 3`:**

- Hard (q=3): `newInterval = max(currentInterval + 1, round(currentInterval * 1.2))`
- Good (q=4): `newInterval = round(currentInterval * EF')`
- Easy (q=5): `newInterval = round(currentInterval * EF' * 1.3)`  // 1.3 is "easy bonus"

Ensure `newInterval >= previousInterval + 1` to prevent interval collapse (guardrail).

**Cap intervals at a sane max** (e.g., 365 days) to avoid weird edge cases with very old cards.

**Schedule next due:** `due = now + newInterval * 24 * 3600 * 1000`.

### Lapse handling (Again on review card)

When a `review` card gets `q = 0` (Again):

1. `lapses += 1`
2. `ef = max(1.3, ef - 0.2)` — lapse penalty on ease
3. State → `relearning`, `stepIndex = 0`
4. Due in 10 minutes (first relearning step)
5. Store `previousInterval` somewhere to use after relearning graduates.

### Relearning steps (review → review after lapse)

**Relearning steps: [10 minutes].** (Single step — after this, card re-graduates to review.)

- Again on relearning → reset to step 0, due in 10 minutes.
- Good on relearning past last step → graduate back to `review`, new interval = `max(1 day, round(previousInterval * 0.5))` (typical "new interval" = 50% of pre-lapse interval, floor at 1 day).
- Easy on relearning → same as Good but with small bonus, new interval = `max(1 day, round(previousInterval * 0.7))`.

### Queue / scheduler logic

On each render, compute the next card to show from:

1. **Learning/relearning cards** that are due now (their short timers expired). Highest priority.
2. **Review cards** that are due (due <= now), ordered by `due` ascending.
3. **New cards** — up to daily "new cards limit" (default 10/day, user configurable).

If nothing is due, show "All caught up until [time of next card due]".

**Daily limits** (configurable in a Settings panel):
- New cards per day (default: 10)
- Reviews per day (default: 200)

Track a daily counter (reset at local midnight) for how many new cards have been introduced today.

### Interval preview on answer buttons

Below each answer button (Again/Hard/Good/Easy), show the preview of the next interval:
- "< 10m" for sub-hour
- "1d", "3d", "14d" for days
- "2mo", "6mo" for longer

Compute preview by running the scheduler logic without committing state.

## Data model

Use two localStorage keys:

- `flashcards_v1_deck` — array of all cards (the deck itself).
- `flashcards_v1_state` — all review state (split from content so the deck can be updated without losing progress).

Actually — simpler, merge them. Let me re-specify: **one key `flashcards_v1` with both content and state**, but design the update path so I can add new cards via an "Import JSON" that MERGES into the existing deck without wiping progress (match by `id`).

Settings in a separate key: `flashcards_v1_settings`:
```
{
  newCardsPerDay: number,
  reviewsPerDay: number,
  showIntervalPreview: boolean,
  learningSteps: number[],  // in seconds
  relearningSteps: number[]
}
```

## Initial deck content

Seed the app with these 75 cards on first load (if `localStorage` is empty). Use the data below verbatim.

[INSERT 75 CARDS HERE - see separate file `seed-cards.json` I'll provide]

The seed data should be embedded directly in the HTML as a JS constant (e.g., `const SEED_DECK = [...]`). On first run, if no deck exists in localStorage, populate from seed.

## UI requirements

### Layout

Single-page app. Three main views (tabs or navigation at top):

1. **Study** (default) — the card review interface.
2. **Browse** — list of all cards with filtering by tag, state, search by term. Click a card to edit or delete.
3. **Stats** — counts, progress bars, retention estimate, cards due over next 7 days (simple chart or bars).
4. **Settings** — daily limits, step durations, export/import, reset.

### Study view

- Top bar: counters "New: X / Learning: Y / Due: Z"
- Progress bar of today's review session
- Card area (centered, generous whitespace):
  - Tag (small, above)
  - Term (large)
  - (Hidden back initially)
- Click card or press Space/Enter → reveal back (definition + example)
- After reveal, show 4 answer buttons in a row: Again / Hard / Good / Easy with interval preview underneath each
- Hotkeys: Space = reveal; 1/2/3/4 = Again/Hard/Good/Easy; E = edit current card
- Smooth card transitions (fade/slide), but don't over-animate

### Browse view

- Search bar (filter by term, definition, tag)
- Tag filter chips (multi-select)
- State filter (new / learning / review / relearning / all)
- List of cards showing: term, tag, state, next-due date, EF
- Click row → modal with card details + Edit / Delete buttons
- "Add new card" button → modal with form (term, definition, example, tags)

### Settings view

- Daily limits (number inputs)
- Learning steps and relearning steps (comma-separated minutes)
- Export deck as JSON (download)
- Import deck from JSON (merge by ID; show count of added/updated)
- Reset all progress (keeps cards, resets state) — require confirmation
- Nuke everything (delete cards + state) — require double confirmation

### Design

Clean, minimal. Think reading app (Pocket / Reader Mode) — white background, dark text, generous whitespace, one accent color. Readable sans-serif system font stack. No gradients, no shadows beyond subtle focus rings. Dark mode via `prefers-color-scheme` — respect the user's OS setting.

Don't make it look like a 2010 flashcard app. Look at the aesthetic of Anki's newer "AnkiDroid Pure" or the web AnkiWeb interface as rough reference.

## Code organization

Since it's one file, organize the JS with clear section comments and a simple module pattern:

```js
(function() {
  'use strict';

  // === CONSTANTS ===
  const SEED_DECK = [...];
  const DEFAULT_SETTINGS = {...};

  // === STORAGE ===
  const storage = { load, save, loadSettings, saveSettings, reset };

  // === SCHEDULER (SM-2) ===
  const scheduler = {
    applyAnswer(card, grade),
    previewInterval(card, grade),
    pickNextCard(deck, state),
    // ...
  };

  // === STATE (in-memory) ===
  let state = { deck, settings, currentCardId, showingBack, ... };

  // === VIEWS ===
  const views = { study, browse, stats, settings };
  function render() { ... }

  // === EVENTS ===
  function setupKeyboardShortcuts() { ... }
  function setupButtonHandlers() { ... }

  // === INIT ===
  function init() { ... }
  init();
})();
```

Comments should explain SM-2 logic where non-obvious — future me will be grateful.

## Testing

Before declaring done, write out in comments at the top of the `scheduler` section a few worked examples proving the math:

```
// Example 1: New card, first review (Good)
//   state: new → learning, stepIndex=0, due=now+1m
// Example 2: Learning card at step 0, Good
//   state: learning, stepIndex=1, due=now+10m
// Example 3: Learning card at last step, Good
//   state: learning → review, interval=1d, ef=2.5, due=now+1d
// Example 4: Review card interval=10, ef=2.5, Good
//   newInterval = round(10 * 2.5 * (1 + ...)) = 25
//   new ef = 2.5 + (0.1 − (5−4)·(0.08 + (5−4)·0.02)) = 2.5
// Example 5: Review card interval=30, ef=2.5, Again
//   state: review → relearning, stepIndex=0, due=now+10m
//   lapses=1, ef=2.3
// (etc.)
```

Also add a small hidden "dev mode" (activated by `?dev=1` in URL) that shows:
- Current card's internal state (state, ef, interval, due, lapses)
- Button to manually advance clock for testing intervals

## Deliverable checklist

- [ ] Single `index.html` file, no external dependencies (or justified ones)
- [ ] Seed deck of 75 cards embedded
- [ ] Full SM-2 scheduler with learning/relearning/review states, lapse handling, interval caps, EF floor at 1.3
- [ ] Study view with reveal + 4 answer buttons + interval previews + hotkeys
- [ ] Browse view with search, tag/state filters, add/edit/delete cards
- [ ] Stats view with counters and upcoming-reviews forecast
- [ ] Settings view with export/import JSON, daily limits, reset options
- [ ] Dark mode via prefers-color-scheme
- [ ] Mobile-friendly (test in browser DevTools at 375px width)
- [ ] Dev mode (?dev=1) for testing
- [ ] Section comments explaining SM-2 math
- [ ] README.md explaining how to deploy to GitHub Pages

## What I care about

- **Correctness of SM-2 over prettiness.** The math must match canonical SM-2. If you need to simplify anywhere, tell me in the final summary — don't silently cut corners.
- **Maintainability.** I will edit this file myself over time. Clear structure, comments, small focused functions.
- **Data safety.** Export often, import merges safely, no accidental wipes. Double-confirm destructive actions.
- **Performance.** Should be instant up to ~2000 cards. No 500ms lags on click.

## What I don't care about

- Fancy animations, particle effects, gamification (streaks/XP/levels) — don't add them.
- Multi-user support. Single user, single browser.
- Analytics / tracking.
- "Onboarding" flows. I know how to use flashcards.

## Final instruction

Ask me a clarifying question **only** if a genuine ambiguity blocks you. Otherwise, build it. When done, give me a summary of:
1. Any SM-2 decisions you made that weren't fully specified above.
2. Files created.
3. How to deploy to GitHub Pages.
4. Known limitations or TODOs.
