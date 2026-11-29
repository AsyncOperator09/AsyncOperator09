# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Mark Campbell's portfolio: static HTML pages at the root, plus `concept-lab/`, a folder of standalone demos. There is no build step, no root `package.json`, and no linter or formatter configured.

Content is concept-driven, not coursework. The root README states the portfolio does not publish graded solutions or course materials that would violate academic integrity policies. New material should be original explanations, independent examples, and design notes.

## Commands

The only test suite is the sorting visualizer in `concept-lab/sorting/`. Run these from that directory:

```bash
cd concept-lab/sorting
npm test                                               # full suite (node:test, no dependencies)
node --test sorts.test.js                              # one file
node --test --test-name-pattern="quick: sorts random"  # tests whose names match a pattern
```

To view a page locally, serve the repo over HTTP instead of opening the file directly. `app.js` is an ES module, and browsers often block module imports from `file://`. From the repo root, `python3 -m http.server` works; then open `http://localhost:8000/concept-lab/sorting/`.

## Architecture

### Portfolio pages

- `index.html` (landing page) and `resume.html` are self-contained: each has an inline `<style>` block and no `<script>` tags. There is no shared stylesheet, so the palette (`:root` variables such as `--accent: #1f5fbf`) is copied into each page. Changing the theme means editing every file.
- Links between pages are relative (`resume.html`, `concept-lab/sorting/index.html`, and `../../index.html` back from the lab). Keep them relative.
- The root `README.md` is the GitHub profile README. The repo is named after the account (`AsyncOperator09/AsyncOperator09`), so GitHub shows it on the profile page.

### Sorting visualizer (`concept-lab/sorting/`)

The code has three layers, split so the algorithms can be tested without a browser:

1. **`sorts.js`**: each algorithm takes `(array, emit)` and calls `emit(type, i, j)` at each step. It mutates only the array it is given. Event types: `compare` (i, j), `swap` (i, j), `write` (i only; merge), `pivot` (i only; quicksort passes the pivot index as `i`).
2. **`traceSort(name, values)`**: copies the input, runs the algorithm, and returns `{events, sorted, stats}`. Each event is `{type, i, j, array}`, where `array` is a full copy of the state at that step. A final `done` event is appended. The stats are counted from the events.
3. **`app.js`**: replays the events. `step` is the number of events applied, so `step === 0` shows the original input and otherwise bars come from `events[step - 1].array`. `barClass()` maps the current event to highlight classes, and the `.bar.*` CSS and `.legend` in `concept-lab/sorting/index.html` must match them.

Things to know before changing this:

- **`ALGORITHMS` drives the UI and most tests.** The dropdown, info panel, and the generic tests in `sorts.test.js` all iterate over it. A new algorithm needs only an entry there (`label`, `run`, `time`, `space`, `idea`). Algorithm-specific cost tests, like bubble stopping early on sorted input, must be added by hand.
- **Adding an event type** means updating `barClass()`, the `.bar` classes and `.legend` in `concept-lab/sorting/index.html`, and the emit contract comment at the top of `sorts.js`.
- **Snapshots limit array size.** Every event copies the whole array, so memory grows with events times n. The size slider in `concept-lab/sorting/index.html` is capped at 60 for this reason. Raising it would need a lighter recording format.
- **Tests use a seeded RNG** (`seeded()` in `sorts.test.js`). `randomArray` accepts an `rng` argument, so keep randomized tests seeded so failures reproduce.
- **The complexity table in `concept-lab/sorting/README.md` is hand-maintained**, so update it when an algorithm changes.

## Branches

- `gh-pages` (currently checked out) holds the site files. Treat its root as public: anything committed there is likely served by GitHub Pages.
- `main` holds only `README.md`, the profile README.

## Known unfinished placeholders

- The root `README.md` Portfolio Overview table has four `TODO: link to ...` entries.
- `concept-lab/sorting/README.md` ends with a bracketed "Confirm or edit before publishing" note.
