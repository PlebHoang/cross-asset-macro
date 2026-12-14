# Cross-Asset Macro

An interactive equity drawdown case study reading Meta's 2021–2023 collapse (`$382` → `$89`, −77%) and turnaround through nine cross-asset macro tickers, reverse DCF valuation, anchored VWAPs, volatility-adjusted position sizing, and a blind out-of-sample test on Nike (June 2024).

> **Live Dashboard:** Once GitHub Pages is enabled on `main`, view it at [`https://plebhoang.github.io/cross-asset-macro/`](https://plebhoang.github.io/cross-asset-macro/)

---

## The Nine-Ticker Framework

Every chart and date marker ties nine cross-asset signals into three channels:

| Channel | Ticker | Signal Role | Red Condition |
|---|---|---|---|
| **1. Price of Money** | `TNX` / `REAL` | 10Y nominal & real yield (discount rate) | Real yield > 200-day SMA |
| | `CL=F` / `BRN` | Brent & WTI crude (inflation / Fed path) | Brent > 200-day SMA |
| | `GC=F` | Gold (real-rate & haven cross-check) | Gold > 200-day SMA |
| **2. Cash Flows** | `DXY` | US Dollar Index (overseas revenue drag) | DXY > 200-day SMA |
| | `2s10s` | Treasury curve slope (recession odds) | 2s10s < 200-day SMA |
| | `HG` | Copper & Copper/Gold (global growth) | Copper < 200-day SMA |
| **3. Size & Appetite** | `VIX` | Implied volatility (position sizing gate) | 20-day average > 20 |
| | `ES` (`SPY`) | S&P 500 equity beta | SPY < 200-day SMA |
| | `BTC-USD` | Speculative risk-on barometer | BTC < 200-day SMA |

**Regime rule:** Risk-off turns on when **5 or more of 9** flags stay red for 10 trading days (triggered `5 Jan 2022`, cleared `7 Feb 2023`).

---

## Interactive Modules (`index.html`)

- **Live Wiring:** Step through 6 key dates (`Sep 2021` peak → `Feb 2023` turnaround) to see which macro channels turned against Meta and how desk sizing responded.
- **A. Cross-Asset Dashboard & Regime Strip:** 11 synchronized SVG panels with hover crosshairs plus a full-timeline 9-ticker heatmap.
- **B. Reverse DCF:** Interactive discount-rate slider decomposing the `$293` drop into discount-rate impact vs. cash-flow expectations.
- **C. Price, Levels & Catalysts:** Weekly candlesticks, volume-by-price profile, anchored VWAPs (`Mar 2020` low and `Sep 2021` peak), and 1-day post-earnings moves.
- **D. Decision & Sizing:** Probability-weighted Bear/Base/Bull payoff, volatility-adjusted position sizer, and a quarterly fundamental thesis-kill grid.
- **Blind Test (Nike, 28 Jun 2024):** Out-of-sample interactive drill with `localStorage` persistence that locks your diagnosis, odds, sizing, and kill rule before revealing what followed.

---

## Status

| Phase | Description | Status |
|---|---|---|
| 1 | Meta 2021–2023 case study & Nike blind test (`index.html`) | Complete |
| 2 | Repository scaffolding, documentation & GitHub Pages setup | In Progress |
| 3 | Data extraction scripts & additional cross-asset case studies | Pending |

---

## Quick Start

Zero build tools or dependencies required—the entire application is self-contained in [`index.html`](index.html).

1. Read [`PRD.md`](PRD.md) for scope and methodology, and [`AGENTS.md`](AGENTS.md) for repository conventions.
2. Open locally in your browser:
   ```bash
   # Option A: open directly
   xdg-open index.html   # Linux (or `open index.html` on macOS)

   # Option B: serve over HTTP
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

---

## Repository Structure

```text
cross-asset-macro/
├── AGENTS.md       # AI assistant context, invariants, and conventions
├── LICENSE         # MIT License
├── PRD.md          # Requirements, scope, phases, and open questions
├── README.md       # Project overview and quick start
├── index.html      # Self-contained interactive dashboard (HTML/CSS/SVG/JS)
└── .gitignore      # Git ignore patterns
```

---

## Data Sources & Disclaimer

- **Market Data:** Public Yahoo Finance mirrors (Meta, Nike, DXY, VIX, BTC, SPY), US Treasury & FRED yields, EIA spot oil, Investing.com copper export, and daily gold series.
- **Fundamentals:** SEC EDGAR 10-Q/10-K filings and Meta / Nike quarterly earnings releases (links embedded in the *Raw inputs* section of [`index.html`](index.html)).
- **Disclaimer:** This project is an educational and analytical case study, **not investment advice**. Verify any figures against primary filings and your own terminal before making decisions.

---

## Next Action

Push the scaffolded repository to `https://github.com/PlebHoang/cross-asset-macro` and enable **Settings → Pages → Deploy from a branch (`main` / `/ (root)`)** to publish the live dashboard.
