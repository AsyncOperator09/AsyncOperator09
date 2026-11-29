# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Mark Campbell's portfolio: static HTML pages (`index.html`, `resume.html`) and a root `README.md`. There is no build step, no `package.json`, no test suite, and no linter or formatter configured. The HTML pages contain no JavaScript.

Content is concept-driven, not coursework. The root README states the portfolio does not publish graded solutions or course materials that would violate academic integrity policies. New material should be original explanations, independent examples, and design notes.

## Commands

None are configured. To preview a page, open `index.html` or `resume.html` directly in a browser; no server is needed because the pages have no scripts.

## Architecture

### Portfolio pages

- `index.html` (landing page) and `resume.html` each have an inline `<style>` block and no `<script>` tags. There is no shared stylesheet, so the palette (`:root` variables such as `--accent: #1f5fbf`) is copied into both pages. Changing the theme means editing both.
- Internal links are relative: `resume.html`, and `#section` anchors within each page. Keep them relative.
- The root `README.md` is the GitHub profile README. The repo is named after the account (`AsyncOperator09/AsyncOperator09`), so GitHub shows it on the profile page.

### Removed project

The sorting visualizer used to live in `concept-lab/`. It has been moved out of this repo, so there is no `concept-lab/` directory here. Its sibling folder is named `unapproved-sorting-visualizer`, which suggests it is not approved for publication yet. Don't add it back to this repo, or publish it, without the user's confirmation.

## Branches

- `gh-pages` (currently checked out) holds the site files: `index.html`, `resume.html`, `README.md`, `CLAUDE.md`, and `AGENTS.md`. Treat its root as public: anything committed there is likely served by GitHub Pages, so keep private notes out of these files.
- `main` holds only `README.md`, the profile README.

## Known unfinished placeholders

- The root `README.md` Portfolio Overview table has four `TODO: link to ...` entries.
