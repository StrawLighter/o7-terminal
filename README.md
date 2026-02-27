<div align="center">

# O7 Terminal

**Crypto regime trading dashboard**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Kraken](https://img.shields.io/badge/Kraken_API-5741D9?logo=kraken&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/StrawLighter/o7-terminal)

</div>

---

> **Status:** 🟡 In Progress

## Overview

O7 Terminal is a regime-based crypto trading dashboard that classifies market conditions (trending, mean-reverting, volatile, quiet) and surfaces regime-appropriate strategies. Built for systematic traders who want a unified view of market structure across multiple timeframes and pairs.

## Features

- **Regime Detection** — HMM-based market regime classification across BTC, ETH, and altcoins
- **Strategy Selector** — Auto-recommends strategies based on detected regime (momentum, mean-reversion, breakout)
- **Live Order Book** — Real-time depth visualization via Kraken WebSocket
- **Multi-Timeframe Analysis** — 1m, 5m, 1h, 4h, 1D views with regime overlay
- **Signal Dashboard** — Aggregated technical signals with confidence scoring
- **Backtesting Engine** — Walk-forward backtests with regime-conditional performance splits
- **Risk Monitor** — Position sizing, drawdown tracking, and correlation analysis

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Dashboard | Streamlit |
| Data Processing | Pandas, NumPy |
| ML / Regimes | scikit-learn, hmmlearn |
| Exchange | Kraken REST + WebSocket API |
| Charting | Plotly, Lightweight Charts |
| Database | SQLite / DuckDB |
| Deployment | Streamlit Cloud / Docker |

## Screenshot

> *Screenshot coming soon*

## Getting Started

```bash
git clone https://github.com/StrawLighter/o7-terminal.git
cd o7-terminal
pip install -r requirements.txt
cp .env.example .env
# Add your Kraken API keys
streamlit run app.py
```

## License

MIT

---

<div align="center">
  <sub>Built by <a href="https://github.com/StrawLighter">Orchard 7</a></sub>
</div>
