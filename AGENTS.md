# AGENTS.md — cross-asset-macro

## Project Overview
`cross-asset-macro` is an interactive financial case-study dashboard analyzing equity drawdowns through nine cross-asset macro tickers, reverse DCF valuation, anchored VWAP technicals, volatility-adjusted position sizing, and fundamental thesis-kill rules. Its primary deliverable is a self-contained static web application ([`index.html`](index.html)) featuring the Meta (2021–2023) study and an out-of-sample Nike (June 2024) blind test.

## Project Type
`software` + `research` hybrid (zero-build static web application and quantitative case-study documentation).

## Tech Stack
- **Frontend:** Vanilla HTML5, CSS3 (custom properties, light/dark `prefers-color-scheme`), ES6+ JavaScript, inline procedural SVG charts.
- **Typography:** IBM Plex Sans, IBM Plex Sans Condensed, IBM Plex Mono (loaded via Google Fonts with system fallbacks).
- **Persistence:** Browser `localStorage` (`nke-blind-v1`) for locking blind-test responses.
- **Hosting:** Static file / GitHub Pages (no bundler, no backend, no runtime dependencies).

## Constraints and Rules
1. **Self-Contained Deployability:** Keep [`index.html`](index.html) runnable directly from disk or GitHub Pages without requiring a build step unless Phase 3 explicitly introduces a build pipeline in `PRD.md`.
2. **Data Integrity:** Do not alter embedded historical price arrays (`D.s`, `D.sma`, `D.ohlc`, `D.snap`, `D.blind`, `D.reveal`) or SEC EDGAR citations without documenting the primary source and recalculating dependent flags.
3. **Educational Framing:** Maintain clear non-investment-advice disclaimers across documentation and UI copy.
4. **Minimal Structure (ICM / YAGNI):** Create new directories (`scripts/`, `data/`, `cases/`, `docs/decisions/`) only when adding files that belong in them.

## Repository Layout
```text
.
├── .gitignore      # OS, editor, and temporary file exclusions
├── AGENTS.md       # L0 router: project overview, rules, layout, conventions
├── LICENSE         # MIT License
├── PRD.md          # Scope, phases, risks, and open questions
├── README.md       # Human-facing overview, framework summary, and quick start
└── index.html      # Complete interactive Meta + Nike blind-test dashboard
```

## Conventions
- **Commits:** Use Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `scaffold:`).
- **Branching:** `main` is always deployable to GitHub Pages; develop larger changes on short-lived feature branches (`feat/<topic>`).
- **Growth Rules:**
  - Add data-fetching or build scripts under `scripts/`
  - Add additional stock case studies under `cases/<ticker-year>/` with a `CONTEXT.md` contract per folder
  - Record architectural changes (e.g., splitting `index.html` into modules) as numbered ADRs in `docs/decisions/NNN-<title>.md`

## Current Status
- **Active Phase:** Phase 2 — Repository scaffolding, documentation, and initial GitHub publish.
- **Next Milestone:** Push to `https://github.com/PlebHoang/cross-asset-macro` and enable GitHub Pages on `main`.

## Maintainer
- **PlebHoang** (`hoangnguyenkhoi07@gmail.com`) — Repository owner & author.
