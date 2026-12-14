# AGENTS.md — cross-asset-macro

## Project Overview
`cross-asset-macro` is a static web dashboard for equity drawdown analysis. It combines nine cross-asset tickers, reverse DCF valuation, anchored VWAP levels, position sizing, and quarterly kill rules. The primary file is [`index.html`](index.html), which pairs the Meta (2021–2023) case study with an out-of-sample Nike (28 June 2024) blind test.

## Project Type
`software` + `research` hybrid (zero-build static HTML application and quantitative case-study documentation).

## Tech Stack
- **Frontend:** Vanilla HTML5, CSS3, ES6+ JavaScript, inline SVG charts.
- **Typography:** IBM Plex Sans, IBM Plex Sans Condensed, IBM Plex Mono (Google Fonts with system fallbacks).
- **Persistence:** Browser `localStorage` (`nke-blind-v1`) for blind-test entries.
- **Hosting:** Static files or GitHub Pages.

## Constraints and Rules
Follow these rules for all repository changes:

1. Keep [`index.html`](index.html) self-contained so it runs directly from disk or GitHub Pages without a build step.
2. Do not change embedded market series (`D.s`, `D.sma`, `D.ohlc`, `D.snap`, `D.blind`, `D.reveal`) without updating the primary source citation and recalculating dependent flags.
3. Keep the non-investment-advice disclaimer visible in [`README.md`](README.md) and [`index.html`](index.html).
4. Create new folders (`scripts/`, `cases/`, `docs/decisions/`) only when you add files that belong in them.
5. Run `self_check.py` and `verify-geometry.py` after any change to a diagram file under `docs/diagrams/`.

## Repository Layout
```text
.
├── .gitignore
├── AGENTS.md
├── LICENSE
├── PRD.md
├── README.md
├── index.html
├── assets/
│   ├── diagram-decision.png
│   ├── diagram-transmission.png
│   └── preview-*.png
└── docs/
    └── diagrams/
        ├── cross-asset-transmission.html
        └── decision-pipeline.html
```

## Directions for Contributors and Agents
1. Open [`PRD.md`](PRD.md) to check project scope and open questions before starting feature work.
2. Use Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`) on every commit.
3. Keep `main` ready for GitHub Pages deployment at all times.
4. Create a short branch (`feat/<topic>`) for multi-file changes, then merge it into `main` after verification.
5. Store new case studies in `cases/<ticker-year>/` with one `CONTEXT.md` contract per folder.
6. Store data-fetch scripts in `scripts/` and record architectural changes in `docs/decisions/NNN-<title>.md`.

## Current Status
- **Active Phase:** Phase 2 — Repository documentation, visual assets, and GitHub Pages publishing.
- **Maintainer:** PlebHoang (`hoangnguyenkhoi07@gmail.com`).
