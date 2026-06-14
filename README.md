# Cryptocurrency Anomaly Detection & Interactive Dashboard

Detecting anomalous price movements in **Bitcoin (BTC)** using technical indicators
and statistical methods, with an **interactive Plotly/Dash dashboard** for exploring
the results.

---

## Overview

This project builds an end-to-end pipeline for spotting unusual Bitcoin price
behavior. It pulls hourly BTC market data from the Yahoo Finance API, engineers
common trading indicators, flags statistically anomalous price movements, analyzes
when those anomalies occur, and presents everything in an interactive dashboard.

**Data source:** [Yahoo Finance](https://finance.yahoo.com) via the
[`yfinance`](https://pypi.org/project/yfinance/) API — hourly BTC-USD data,
downloaded **live at run time**.

> **Note:** Because the data is fetched live (year-to-date), results change each time
> the notebook is run. The figures below reflect a snapshot taken on **June 14, 2026**
> (3,952 hourly records, Jan 1 – Jun 14, 2026). Re-running on another date will
> produce different — but comparable — results.

---

## Key Findings *(snapshot: June 14, 2026)*

- Detected **218 significant price anomalies** (~5.5% of all hours), nearly balanced
  between **107 upward** and **111 downward** movements — challenging the assumption
  that crypto volatility is directionally skewed.
- Price variations follow a **roughly normal distribution centered near zero**,
  suggesting more stability than crypto's volatile reputation implies.
- **Temporal clustering:** anomalies peak in the **14:00–15:00 UTC** window,
  coinciding with the overlap of European afternoon and U.S. morning trading sessions.
- **RSI signal:** average RSI was ~58 during upward anomalies vs. ~31 during downward
  ones, consistent with momentum shifting direction around anomalous moves.

---

## Methods

1. **Data collection** — hourly BTC-USD data via the `yfinance` API.
2. **Feature engineering** — technical indicators including **RSI**, **MACD**,
   **Bollinger Bands**, and rolling mean/standard-deviation statistics.
3. **Anomaly detection** — flagged price movements exceeding a statistical threshold
   on hourly percentage variation.
4. **Analysis** — anomaly distribution, temporal (hour-of-day) patterns, and
   technical-indicator correlations.
5. **Interactive dashboard** — a **Plotly + Dash** app for exploring prices,
   indicators, and detected anomalies.

---

## Tech Stack

`Python` · `Plotly` · `Dash` · `yfinance` · `pandas` · `NumPy`
`matplotlib` · `seaborn`

---

## Dashboard Preview

The dashboard combines KPI cards, price/anomaly plots, technical indicators, and
distribution charts into a single interactive view.

![Dashboard overview](dashboard_overview.png)

Interactive hover tooltips show the exact value for each data point — here, the 15:00 UTC hour has the most anomalies (21).

![Hourly anomaly distribution](dashboard_hourly.png)

---

## Repository Contents

```
.
├── README.md
├── crypto_anomaly_dashboard.ipynb   # Full pipeline: data, indicators, anomalies, dashboard
├── dashboard_overview.png           # Dashboard screenshot (full view)
└── dashboard_hourly.png             # Dashboard screenshot (hourly distribution, hover)
```

---

## How to Run

```bash
# 1. Install dependencies
pip install yfinance pandas numpy plotly dash matplotlib seaborn

# 2. Open the notebook
jupyter notebook crypto_anomaly_dashboard.ipynb

# 3. The dashboard cell launches a local Dash server (http://127.0.0.1:8050).
#    Open that address in a browser to interact with it.
```

> **Note:** The dashboard runs as a local web app, so it is best viewed by running
> the notebook locally. Static charts (price movement, anomaly distribution, temporal
> analysis) render directly in the notebook on GitHub.

---

## Possible Extensions

- Replace the threshold rule with model-based detection (Isolation Forest, LSTM autoencoder).
- Extend beyond BTC to a multi-asset dashboard (ETH, XRP, etc.).
- Cross-reference detected anomalies with external market events to study potential drivers.

---

## Author

**Ruimin (Sylvia) Pei** — M.S. Business Analytics & AI, Johns Hopkins University
[LinkedIn](https://www.linkedin.com/in/ruiminpei/)
