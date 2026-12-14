# PRD — Cross-Asset Macro Case Studies

> **Status:** Phase 2 (Repository Scaffolding & Publishing)
> **Owner:** PlebHoang
> **Date:** 2026-12-14

## 1. Purpose
Bridge macro regime analysis with single-stock fundamental valuation and risk sizing. Rather than treating macro indicators or company filings in isolation, this project demonstrates a repeatable workflow—using Meta's 2021–2023 drawdown and an out-of-sample Nike blind test—to separate discount-rate noise from broken business fundamentals and size positions systematically.

## 2. Scope

### In Scope
- Self-contained interactive dashboard ([`index.html`](index.html)) covering:
  - 9-ticker cross-asset regime wiring (`TNX`/`REAL`, `OIL`, `GOLD`, `DXY`, `2s10s`, `HG`, `VIX`, `ES`/`SPY`, `BTC`)
  - Synchronized multi-panel SVG charts and regime-strip heatmap (`5 of 9` rule)
  - Interactive Reverse DCF sensitivity model and peak-to-trough price bridge
  - Weekly candlestick chart with volume-by-price, anchored VWAPs, and earnings markers
  - Bear/Base/Bull scenario table, volatility-adjusted position sizer, and thesis-kill grid
  - Interactive blind out-of-sample test (Nike, 28 June 2024)
- Clean GitHub repository structure, documentation (`README.md`, `AGENTS.md`, `PRD.md`), and GitHub Pages compatibility.

### Out of Scope
- Live brokerage integration, real-time market data APIs, or automated trade execution.
- Personalized financial or investment advice.
- Backend database or user authentication server.

## 3. Success Criteria
1. Repository initializes cleanly with zero extraneous/temporary files and passes standard documentation discovery (`README.md`, `AGENTS.md`, `PRD.md`).
2. `index.html` loads cleanly both via local HTTP server and via GitHub Pages (`https://plebhoang.github.io/cross-asset-macro/`) with all charts, interactive sliders, presets, and the Nike blind test functioning identically to the original artifact.
3. All primary SEC filing links and data caveats remain accurately documented.

## 4. Phases

### Phase 1 — Core Interactive Case Study (Complete)
- Built self-contained HTML/CSS/SVG/JS dashboard (`Meta drawdown dashboard.html`, renamed to `index.html`).
- Embedded weekly 2021–2023 macro/price series, Meta OHLC + volume profile, and Nike blind-test snapshot & reveal.

### Phase 2 — Repository Scaffolding & GitHub Pages Publish (In Progress)
- Rename deliverable to `index.html` for clean URLs and root GitHub Pages hosting.
- Add `README.md`, `AGENTS.md`, `PRD.md`, `.gitignore`, and `LICENSE`.
- Initialize Git, commit initial scaffold, push to `PlebHoang/cross-asset-macro`, and configure GitHub repo metadata & Pages.

### Phase 3 — Modularization & Additional Case Studies (Pending)
- Extract reproducible Python/JS data-fetch scripts into `scripts/` (FRED, Yahoo Finance, SEC EDGAR helpers).
- Add new single-stock drawdown case studies (e.g., under `cases/`) sharing common chart/DCF components.

## 5. Risks and Mitigations

| Risk | Severity | Likelihood | Mitigation |
|---|---|---|---|
| Data proxy drift (SPY vs. ES, spot oil vs. front-month futures) | Low | High | Explicitly document proxies in `README.md` and the *Raw inputs* / *What this rests on* sections of `index.html`. |
| In-sample overfitting on the 5-of-9 regime threshold | Med | Med | Label the 5-of-9 rule clearly as an exploratory heuristic and pair it with out-of-sample blind tests (starting with Nike). |
| Single-file maintainability as case studies grow | Low | Med | Keep `index.html` zero-build for Phase 1–2; split shared CSS/JS and data JSON only when adding Case Study #2 in Phase 3. |

## 6. Open Questions
- [ ] Should future case studies live in separate folders (`cases/nke-2024/`, etc.) linked from a hub `index.html`, or remain standalone HTML artifacts?
- [ ] Do we want to add a reproducible data-pipeline script in `scripts/` to refresh the embedded JSON `D` object from FRED/Yahoo Finance?
- [ ] Should `og:image` / social preview screenshot assets be added to `assets/` for nicer link previews when sharing the GitHub Pages URL?
