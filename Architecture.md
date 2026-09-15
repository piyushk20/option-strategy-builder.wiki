# 🏗️ Architecture

This page documents the full-stack architecture, data flow, module responsibilities, and API surface of the Elite Option Strategy Builder.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    BROWSER (Port 5174)                  │
│           React 18 + TypeScript + Vite                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  App.tsx     │  │ OhlScanner   │  │ Quantsapp    │  │
│  │  (Strategy   │  │ View.tsx     │  │ OiChart.tsx  │  │
│  │   Workbench) │  │ (OHL Tab)    │  │ (OI Bar Tab) │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
│         │                 │                  │           │
│         └─────────────────┼──────────────────┘          │
│                           │  /api/* (Vite Proxy)        │
└───────────────────────────┼─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│               FastAPI Backend (Port 8005)                │
│                                                          │
│  ┌─────────────────┐   ┌──────────────────────────────┐ │
│  │   main.py        │   │       services/              │ │
│  │   (Router &      │   │  jugaad_ohl_scanner.py       │ │
│  │    Middleware)   │   │  ohl_service.py              │ │
│  │                  │   │  elder_impulse_service.py    │ │
│  │   greeks_engine  │   │  vcp_service.py              │ │
│  │   strategist_    │   │  high_momentum_service.py    │ │
│  │   engine         │   │  analyzer_service.py         │ │
│  └─────────────────┘   │  straddle_service.py          │ │
│                         │  scanner_service.py           │ │
│                         └──────────────────────────────┘ │
│                                    │                      │
│  ┌─────────────────────────────────▼──────────────────┐  │
│  │              nse_fetcher.py                         │  │
│  │  (NSE India v3 API + jugaad-data NSELive adapter)  │  │
│  └─────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼──────────────────┐
        ▼                   ▼                  ▼
   jugaad-data          NSE India          Yahoo Finance
   NSELive()            v3 REST API        (fallback OHLCV)
   (Live F&O quotes)    (Option chains)    (Historical data)
```

---

## Backend Module Responsibilities

| Module | File | Responsibility |
|--------|------|----------------|
| **API Router** | `backend/main.py` | FastAPI app, CORS middleware, endpoint registration, startup events |
| **NSE Fetcher** | `backend/nse_fetcher.py` | All NSE India v3 API calls: option chains, futures data, OI spurts, lot sizes |
| **Greeks Engine** | `backend/greeks_engine.py` | Black-Scholes model: Delta, Gamma, Theta, Vega, Rho; implied volatility surface |
| **Strategist Engine** | `backend/strategist_engine.py` | Saliba spread recommendation engine (Ch. 1–8), payoff computation |
| **jugaad OHL Scanner** | `backend/services/jugaad_ohl_scanner.py` | Real-time NSE tick streaming via `NSELive().stock_quote_fno()` |
| **OHL Service** | `backend/services/ohl_service.py` | OHL signal detection, confluence matching, background scan orchestration |
| **Elder Impulse Service** | `backend/services/elder_impulse_service.py` | EMA(13) + MACD histogram + ADX(14) + Supertrend scanner |
| **VCP Service** | `backend/services/vcp_service.py` | Minervini 8-stage trend template + VCP pattern recognition |
| **High Momentum Service** | `backend/services/high_momentum_service.py` | 3-step EMA stack + ADX + CRS momentum screener |
| **Analyzer Service** | `backend/services/analyzer_service.py` | Option Chain multi-timeframe OI shift analyzer |
| **Straddle Service** | `backend/services/straddle_service.py` | ATM straddle pricing, Max Pain computation, straddle rolling |
| **Scanner Service** | `backend/services/scanner_service.py` | Futures buildup, OI spurts, change-in-OI classification |

---

## Frontend Component Map

| Component | File | Responsibility |
|-----------|------|----------------|
| **Strategy Workbench** | `frontend/src/App.tsx` | Option chain, payoff chart, Greeks display, leg manager, all tabs |
| **OHL Scanner View** | `frontend/src/components/OhlScannerView.tsx` | Live OHL table, filtering, sorting, confluence tags, export to workbench |
| **Quantsapp OI Chart** | `frontend/src/components/QuantsappOiChart.tsx` | Horizontal/Vertical OI bar visualizer, Total OI and Change in OI modes |
| **TradingView Modal** | `frontend/src/components/TradingViewChartModal.tsx` | Dual candlestick engine: SVG native intraday + TradingView widget embed |

---

## Data Flow: Option Chain

```
User selects symbol + expiry
        │
        ▼
GET /api/nse/chain?symbol=NIFTY&expiry=2024-09-26
        │
        ▼
nse_fetcher.py → NSE India getOptionChain API
        │
        ▼
Parse strike data: CE/PE OI, Volume, IV, LTP, Greeks
        │
        ▼
greeks_engine.py → Black-Scholes Delta/Gamma/Theta/Vega
        │
        ▼
JSON response → Frontend option chain table + Near-ATM OI tab
```

---

## Data Flow: Live OHL Scanner

```
User opens OHL Scanner tab
        │
        ▼
GET /api/ohl/results (or POST /api/ohl/scan)
        │
        ▼
jugaad_ohl_scanner.py → NSELive().stock_quote_fno(symbol)
   Parallel threads across 15+ F&O symbols (~3–4 seconds)
        │
        ▼
ohl_service.py:
  • |Open - Low| / Open ≤ 0.25% AND LTP ≥ Open  → Open=Low (Bullish)
  • |Open - High| / Open ≤ 0.25% AND LTP ≤ Open → Open=High (Bearish)
  • Spot + Option confluence detection → 🔥 tag
        │
        ▼
JSON: [{symbol, strike, type, signal, open, high, low, ltp, oi, volume, change%}]
        │
        ▼
OhlScannerView.tsx → Live table with sort/filter + 1-click chart modal
```

---

## API Reference Summary

See [[API-Reference]] for the complete endpoint documentation.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Backend health check |
| GET | `/api/nse/chain` | Live option chain for symbol+expiry |
| GET | `/api/nse/oi-spurts` | Real-time OI spurt leaders |
| GET | `/api/nse/change-in-oi` | Change-in-OI ranking |
| GET | `/api/nse/futures-buildup` | Futures positioning quadrants |
| GET | `/api/ohl/results` | Current OHL scan results |
| GET | `/api/ohl/status` | Scanner status and last scan time |
| POST | `/api/ohl/scan` | Trigger a fresh OHL scan |
| POST | `/api/nse/recommend` | Get Saliba strategy recommendation |
| POST | `/api/payoff` | Compute P&L payoff for multi-leg position |
