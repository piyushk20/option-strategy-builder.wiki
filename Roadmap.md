# 🗺️ Roadmap & Changelog

Current status of the platform, upcoming features, and the full changelog.

---

## 🟢 Current Status: v2.6.0 Institutional Edition

**Backend:** `http://127.0.0.1:8005` — FastAPI + Uvicorn  
**Frontend:** `http://localhost:5174` — Vite + React 18 + TypeScript  
**Data Engine:** `jugaad-data` NSELive — real-time NSE tick streaming  
**Last Updated:** September 2026

---

## ✅ Completed Features

### Core Platform
- [x] Full-stack FastAPI + React 18 + TypeScript architecture
- [x] Live NSE Option Chain with real-time Greeks (Delta, Gamma, Theta, Vega, Rho)
- [x] Interactive SVG Payoff Profile with expiry date and price movement sliders
- [x] Black-Scholes Greeks computation engine (NumPy + SciPy)
- [x] Multi-leg Option Strategy Workbench
- [x] 1-click contract loading from any scanner result

### Option Chain Analytics
- [x] Near-ATM Open Interest Concentration tab (ATM ± 3 / ± 5 Strikes)
- [x] ATM Micro-Matrix with highlighted ATM row and relative volume bars
- [x] Near-ATM PCR with dynamic sentiment indicators (Bullish / Bearish / Neutral)
- [x] Visual OI Concentration dual-color progress bar
- [x] Custom depth toggle (ATM ± 3 vs ATM ± 5)

### OI Visualizer
- [x] Quantsapp-style Horizontal Bar Visualizer (side-by-side Call vs Put)
- [x] Classic Vertical OI distribution bar layout
- [x] Total OI mode and Change-in-OI mode
- [x] Real-time PCR tracking across all strikes

### Live OHL Momentum Scanner (jugaad-data)
- [x] Real-time Open=High / Open=Low signal detection across 24 F&O symbols
- [x] 100% authentic NSE tick data via `NSELive().stock_quote_fno()`
- [x] Spot-Option confluence detection and tagging (🔥)
- [x] Dual-engine candlestick chart modal (SVG native + TradingView)
- [x] VWAP, EMA-9 overlays on native candlestick engine
- [x] 1-click export from OHL scanner to Option Workbench

### Anthony Saliba Spreads (Ch. 1–8)
- [x] Ch. 1: Covered-Write / Buy-Write with return calculations
- [x] Ch. 2: Verticals (Bull/Bear Call & Put) + Box Spread Parity arbitrage
- [x] Ch. 3: Collars, Reverse-Collars, and all 4 Saliba variants + dynamic playbooks
- [x] Ch. 4: Straddles & Strangles with dual-side stop loss rules
- [x] Ch. 5: Long/Iron Butterflies and Long/Iron Condors
- [x] Ch. 6: Calendar Time Spreads with Jelly Roll parity
- [x] Ch. 7: Front Ratio Spreads (1×2 and 2×3)
- [x] Ch. 8: Volatility Ratio Backspreads (Call and Put)

### Technical Screeners
- [x] Elder Impulse Pro Scanner (EMA13 + MACD Hist + ADX + Supertrend)
- [x] Minervini 8-Stage VCP Screener with backtest lab
- [x] High Momentum 3-Step Screener (EMA Stack + ADX + CRS vs Nifty)
- [x] Futures Positioning Quadrants (Long Buildup / Short Buildup / etc.)

---

## 🚧 In Progress

- [ ] **Intraday Option Chain Heatmap**: Color-coded OI heat map across strikes and time
- [ ] **IV Surface Visualization**: 3D implied volatility surface across strikes and expiries
- [ ] **Alerts & Notifications**: Browser push alerts when OHL signals trigger
- [ ] **Multi-expiry Strategy Builder**: Build calendar spreads directly from the chain

---

## 📋 Planned Features (Upcoming)

### v2.7.0 — Live Alerts & Notifications
- [ ] Browser push notifications for OHL signals at market open
- [ ] Configurable alert thresholds per symbol
- [ ] Alert history log

### v2.8.0 — Advanced Greeks Dashboard
- [ ] Full Greeks surface across all strikes (3D Plotly visualization)
- [ ] Portfolio-level aggregate Greeks for all open positions
- [ ] Greeks P&L attribution: delta P&L vs theta P&L vs vega P&L

### v2.9.0 — Historical Backtesting
- [ ] Full historical backtest engine for OHL signals (rolling 3/6/12 month)
- [ ] Win rate, average return, and drawdown statistics per symbol
- [ ] Export backtest results to Excel

### v3.0.0 — AI-Assisted Strategy Recommendations
- [ ] LLM-powered Saliba strategy selector from natural language: "I expect NIFTY to fall 2% this week"
- [ ] Risk-adjusted position sizing recommendations
- [ ] Greek profile auto-balancing suggestions

---

## 📅 Changelog

### v2.6.0 — September 2026
- **NEW**: `jugaad-data` Live NSE OHL engine replacing all synthetic heuristics
- **NEW**: Dual-engine candlestick modal (native SVG + TradingView)
- **NEW**: Spot-Option confluence detection (🔥 tag)
- **NEW**: Full Quantsapp-style Horizontal OI Bar Visualizer
- **NEW**: VWAP and EMA-9 overlays on native candlestick
- **UPDATED**: `README.md` and `ABOUT.md` with platform screenshots
- **UPDATED**: Graphify knowledge graph (36,065 nodes, 62,283 edges)

### v2.5.0 — August 2026
- **NEW**: Near-ATM OI Concentration tab (ATM ± 3 / ± 5)
- **NEW**: ATM Micro-Matrix with 1-click leg execution
- **NEW**: Anthony Saliba Chapters 5–8 (Butterflies, Condors, Calendars, Ratios, Backspreads)
- **UPDATED**: Elder Impulse Pro Scanner with ADX + Supertrend

### v2.0.0 — July 2026
- **NEW**: Full React 18 + TypeScript + Vite frontend migration
- **NEW**: Anthony Saliba Chapters 1–4 (Covered-Write, Verticals, Collars, Straddles)
- **NEW**: Black-Scholes Greeks engine
- **NEW**: Interactive Payoff Profile with sliders

### v1.0.0 — June 2026
- Initial release: Live option chain, Elder Impulse Scanner, Minervini VCP Screener
