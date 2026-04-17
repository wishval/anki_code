# Interview Flashcards

A single-file, self-contained flashcards app with a full SM-2 scheduler (learning steps, graduation, lapses, relearning, EF floor at 1.3, interval cap at 365d). All state lives in `localStorage`. No backend, no build step, no dependencies.

## Use

Open `index.html` in a browser. On first load the app seeds itself with 75 interview-vocabulary cards.

**Hotkeys (Study view):** `Space` reveal · `1`/`2`/`3`/`4` Again/Hard/Good/Easy · `E` edit current card.

**Dev mode:** append `?dev=1` to the URL to expose a panel that shows the current card's internal state and lets you skew the clock (+1m / +10m / +1h / +1d / +7d / -1d) to test intervals.

## Deploy to GitHub Pages

1. Commit `index.html` to the repo root on `main` (or whichever branch you expose).
2. In GitHub → **Settings → Pages**, set **Source** to *Deploy from a branch*, pick the branch, and leave folder as `/ (root)`.
3. Save. The app will be served at `https://<user>.github.io/<repo>/`.

The file has no runtime fetches, so it works offline after first load.

## Data

- `flashcards_v1` — deck + per-card SM-2 state
- `flashcards_v1_settings` — daily limits, steps, preview toggle
- `flashcards_v1_daily` — today's counters (reset at local midnight)

Use **Settings → Export JSON** regularly. **Import JSON** merges by `id` — existing cards keep their review state unless the incoming payload carries full SM-2 fields (full export format), in which case those win.

## Known limitations / decisions

- **Learning "Hard"** keeps the card on the current step (repeats the same short interval). This isn't in canonical SM-2 (it has no notion of Hard during learning) — matches Anki behavior.
- **Interval cap** is a flat 365 days; no per-card max.
- **Retention %** on the Stats view is a rough approximation (`1 − lapses / introduced`), not a proper FSRS-style retention estimate.
- **Single-device.** No sync. Export to move between browsers.
