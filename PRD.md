# PRD — Cross-Asset Macro Case Studies

> **Status:** Phase 2 (Repository Documentation & Visual Assets)
> **Owner:** PlebHoang
> **Date:** 2026-12-14

## 1. Purpose
This project pairs macro regime tracking with single-stock valuation and risk sizing. Using Meta's 2021–2023 drawdown (`$382` to `$89`) and an out-of-sample Nike blind test (28 June 2024), the dashboard shows how to separate discount-rate shifts from broken business fundamentals.

## 2. Scope

### In Scope
- Self-contained interactive dashboard ([`index.html`](index.html)) covering:
  - Nine-ticker cross-asset wiring (`TNX`/`REAL`, `OIL`, `GOLD`, `DXY`, `2s10s`, `HG`, `VIX`, `ES`/`SPY`, `BTC`)
  - Synchronized multi-panel SVG charts and the `5 of 9` regime strip
  - Interactive Reverse DCF curve and peak-to-trough waterfall bridge
  - Weekly candlestick chart with volume-by-price, anchored VWAPs, and earnings moves
  - Bear/Base/Bull payoff table, volatility-adjusted position sizer, and thesis-kill grid
  - Interactive Nike blind test (`nke-blind-v1` in `localStorage`)
- Editorial architecture and decision-flow diagrams (`docs/diagrams/*.html` and `assets/diagram-*.png`).
- Static section previews (`assets/preview-*.png`) and repository documentation (`README.md`, `AGENTS.md`, `PRD.md`).

### Out of Scope
- Live brokerage connections, real-time price feeds, or automated order execution.
- Financial or investment advice.
- Backend servers or user authentication.

## 3. Success Criteria
1. Opening [`index.html`](index.html) locally or on GitHub Pages renders all interactive charts, sliders, presets, and the Nike blind test with zero console errors.
2. Every diagram HTML file passes `self_check.py` and `verify-geometry.py` with zero findings.
3. All SEC EDGAR links, market data sources, and proxy notes remain accurate.

## 4. Phases

### Phase 1 — Core Case Study (Complete)
- Built the self-contained dashboard (`index.html`, renamed from `Meta drawdown dashboard.html`).
- Embedded weekly 2021–2023 macro series, Meta OHLC data, quarterly fundamentals, and the Nike blind test.

### Phase 2 — Repository Polish & GitHub Pages (In Progress)
- Added `README.md`, `AGENTS.md`, `PRD.md`, `.gitignore`, and `LICENSE`.
- Generated dashboard screenshots and two editorial SVG/PNG diagrams.
- Pushed `main` to `PlebHoang/cross-asset-macro` and prepared GitHub Pages deployment.

### Phase 3 — Modularization & New Case Studies (Pending)
- Add reproducible data-fetch scripts in `scripts/` for FRED, Treasury, and Yahoo Finance series.
- Add new stock drawdown studies under `cases/` if the repository expands beyond Meta and Nike.

## 5. Risks and Mitigations

| Risk | Severity | Likelihood | Mitigation |
|---|---|---|---|
| Proxy differences (`SPY` for `ES`, spot oil for futures) | Low | High | State every proxy in [`README.md`](README.md) and the *Raw inputs* section of [`index.html`](index.html). |
| In-sample bias on the `5 of 9` threshold | Med | Med | Label the threshold as exploratory and pair it with blind out-of-sample tests. |
| Single-file size as case studies grow | Low | Med | Keep `index.html` zero-build for Phase 1–2; split shared modules only in Phase 3. |

## 6. Open Questions
- [ ] Should future case studies live in `cases/<ticker-year>/` linked from a hub `index.html`, or stay standalone HTML files?
- [ ] Do we want Python scripts in `scripts/` to rebuild the embedded `D` JSON object from primary CSV/API exports?
