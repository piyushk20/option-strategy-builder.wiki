# 📈 Elite Option Strategy Builder — Wiki

Welcome to the official documentation wiki for the **Elite Option Strategy Builder** — an institutional-grade, full-stack quantitative options analysis and trade engineering platform for the **National Stock Exchange of India (NSE)**.

---

## 📸 Platform at a Glance

| Option Strategy Workbench | Quantsapp OI Visualizer |
|:---:|:---:|
| ![Strategy Builder](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/01_strategy_builder.png) | ![OI Bars](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/02_quantsapp_oi_bars.png) |

| Live OHL Momentum Scanner | Candlestick Chart Modal |
|:---:|:---:|
| ![OHL Scanner](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/03_ohl_momentum_scanner.png) | ![Candlestick](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/04_strike_candlestick_chart.png) |

---

## 🗺️ Wiki Navigation

| Page | Description |
|------|-------------|
| [[Home]] | You are here — platform overview and quick links |
| [[Getting-Started]] | Prerequisites, installation, and local dev setup |
| [[Architecture]] | Full-stack architecture, data flow, and API reference |
| [[Features-Overview]] | Complete feature catalogue with screenshots |
| [[OHL-Scanner]] | Live Open=High/Open=Low institutional momentum engine |
| [[Option-Strategies]] | Anthony Saliba spreads framework (Ch. 1–8) |
| [[Technical-Screeners]] | Elder Impulse, Minervini VCP, High Momentum scanners |
| [[API-Reference]] | Backend FastAPI endpoint documentation |
| [[Roadmap]] | Current status, upcoming features, and changelog |

---

## ⚡ Quick Start

```bash
# 1. Start Backend (FastAPI, Port 8005)
python backend/main.py

# 2. Start Frontend (Vite + React, Port 5174)
cd frontend && npm run dev
```

Then open `http://localhost:5174/` in your browser.

> **Health Check**: `GET http://127.0.0.1:8005/health` → `{"status": "healthy"}`

---

## 🏗️ Tech Stack Summary

| Layer | Tech | Port |
|-------|------|------|
| Backend API | Python 3.10+, FastAPI, Uvicorn, jugaad-data | `8005` |
| Frontend UI | React 18, TypeScript, Vite, Recharts | `5174` |
| Data Engine | jugaad-data, NSE India v3 API, Zerodha Kite | — |

---

## 📝 Disclaimer

> This platform is developed strictly for **educational and quantitative analysis purposes**. Options trading involves substantial risk of capital loss. Always perform your own risk assessments and consult a certified financial advisor before trading live markets.
