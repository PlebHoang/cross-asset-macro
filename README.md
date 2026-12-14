# Cross-Asset Macro

Meta fell 77% between September 2021 (`$382`) and November 2022 (`$89`). Higher real yields explain roughly a third of that drop on a reverse DCF, while lower expected cash flows explain about two thirds. This interactive case study tracks that collapse and the 2023 turnaround across nine macro tickers, then tests the same checklist blind on Nike (`28 June 2024`).

**Live dashboard:** [`https://plebhoang.github.io/cross-asset-macro/`](https://plebhoang.github.io/cross-asset-macro/) *(zero build steps; everything runs from [`index.html`](index.html))*

![Live wiring across nine cross-asset tickers on 27 October 2022](assets/preview-wiring.png)
*Six dated checkpoints drive the nine-ticker wiring diagram, desk sizing rules, and charts below.*

---

## How the Nine Tickers Connect

Every chart in [`index.html`](index.html) reads the same nine series across three channels: discount rate, expected cash flows, and position-sizing risk. When five or more flags stay red for ten trading days, the regime switches to risk-off and cuts maximum position size in half.

![Architecture diagram of the three macro channels feeding the regime gate, reverse DCF, and position sizer](assets/diagram-transmission.png)
*Source diagram: [`docs/diagrams/cross-asset-transmission.html`](docs/diagrams/cross-asset-transmission.html).*

| Channel | Ticker | Role in the Model | Red Rule |
|---|---|---|---|
| **1. Price of money** | `TNX` / `REAL` | 10-year nominal and real yield | Real yield above 200-day average |
| | `CL=F` / `BRN` | Brent and WTI crude oil | Brent above 200-day average |
| | `GC=F` | Gold cross-check on real yields | Gold above 200-day average |
| **2. Cash flows** | `DXY` | US Dollar Index (foreign revenue drag) | DXY above 200-day average |
| | `2s10s` | Treasury curve slope | Spread below 200-day average |
| | `HG` | Copper and Copper/Gold ratio | Copper below 200-day average |
| **3. Size and appetite** | `VIX` | Implied equity volatility | 20-day average above `20` |
| | `ES` (`SPY`) | S&P 500 equity beta | SPY below 200-day average |
| | `BTC-USD` | Speculative risk barometer | BTC below 200-day average |

---

## Inside the Dashboard

### Cross-Asset Dashboard and Regime Strip
Hovering any chart locks a shared crosshair across all eleven panels and updates the live value bar. Below the panels, the regime strip lines up Meta's share price against all nine daily flags from 2021 through 2023.

![Synchronized 11-panel cross-asset dashboard with shared date readout](assets/preview-dashboard.png)

![Nine-ticker regime strip heatmap aligned with Meta share price](assets/preview-regime.png)
*The 5-of-9 regime gate turned red on 5 January 2022 and cleared on 7 February 2023.*

### Price, Anchored VWAPs, and Catalysts
Weekly candles sit beside a volume-by-price histogram, historical support levels, and VWAPs anchored at the March 2020 low and September 2021 peak, with one-day post-earnings moves plotted along the bottom axis.

![Meta weekly candlesticks with volume profile, anchored VWAPs, and earnings surprises](assets/preview-price.png)

---

## Separating Macro Noise from a Broken Thesis

Macro headwinds cut position size, while company fundamentals decide whether the thesis still holds. The dashboard pairs an interactive Bear/Base/Bull position sizer with a quarterly kill grid covering daily users, ex-currency revenue, ad impressions, ad pricing, operating margin, free cash flow, and capital discipline.

![Flowchart separating broken company fundamentals from macro regime haircuts](assets/diagram-decision.png)
*Source diagram: [`docs/diagrams/decision-pipeline.html`](docs/diagrams/decision-pipeline.html).*

![Quarterly thesis-kill grid separating multiple noise from business fundamentals](assets/preview-killgrid.png)

---

## Directions

### Open the Dashboard Locally
1. Clone this repository.
2. Open the repository folder in a terminal.
3. Run `python3 -m http.server 8000` to start a local web server.
4. Open `http://localhost:8000` in a web browser.

### Complete the Nike Blind Test
1. Select **Blind test** in the top navigation bar of [`index.html`](index.html).
2. Read the Q4 FY24 Nike filing summary and the 12-month macro sparklines as of `28 June 2024`.
3. Select every ticker that works against the stock.
4. Enter your diagnosis, Bear/Base/Bull values, scenario odds, position size, re-think price, and kill rule.
5. Verify that the three scenario odds total `100`.
6. Click **Lock my answer and reveal** to save your plan in `localStorage` and view the outcome through December 2025.
7. Click **Start over** to clear `localStorage` and reset the form.

### Publish on GitHub Pages
1. Open the repository on GitHub.
2. Open **Settings**, then select **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`.
5. Click **Save**.
6. Wait two minutes, then open `https://plebhoang.github.io/cross-asset-macro/`.

---

## Repository Structure

```text
cross-asset-macro/
├── AGENTS.md                           # Project rules and contributor conventions
├── LICENSE                             # MIT License
├── PRD.md                              # Scope, phases, and open questions
├── README.md                           # Project overview, previews, and directions
├── index.html                          # Self-contained interactive dashboard
├── assets/
│   ├── diagram-decision.png            # Decision flowchart export
│   ├── diagram-transmission.png        # Signal-transmission diagram export
│   ├── preview-dashboard.png           # Cross-asset small-multiples capture
│   ├── preview-killgrid.png            # Quarterly thesis-kill grid capture
│   ├── preview-price.png               # Weekly candles and VWAP capture
│   ├── preview-regime.png              # Nine-ticker regime strip capture
│   └── preview-wiring.png              # Hero and live-wiring capture
└── docs/
    └── diagrams/
        ├── cross-asset-transmission.html
        └── decision-pipeline.html
```

## Status

| Phase | Description | Status |
|---|---|---|
| 1 | Meta 2021–2023 case study and Nike blind test ([`index.html`](index.html)) | Complete |
| 2 | Documentation, visual previews, diagrams, and GitHub Pages setup | In Progress |
| 3 | Data-fetch scripts and additional drawdown studies | Pending |

---

## Data Sources and Disclaimer

- **Market prices:** Public Yahoo Finance mirrors (Meta, Nike, DXY, VIX, BTC, SPY), US Treasury and FRED yields, EIA spot oil, an Investing.com copper export, and a daily gold file. `SPY` stands in for `ES` and spot oil stands in for front-month futures, so exact levels differ slightly from futures screens.
- **Company filings:** SEC EDGAR 10-Q/10-K filings and Meta / Nike quarterly earnings releases, linked directly in the *Raw inputs* section of [`index.html`](index.html).
- **Disclaimer:** This repository is a personal learning exercise, not investment advice. Verify figures against primary filings and your own terminal before acting on them.
