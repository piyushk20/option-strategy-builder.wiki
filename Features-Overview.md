# 🔍 Features Overview

A complete catalogue of all features in the Elite Option Strategy Builder, organized by module.

---

## Module Map

```
Elite Option Strategy Builder
├── 📊 Option Strategy Workbench
│   ├── Live NSE Option Chain
│   ├── Near-ATM OI Concentration (ATM ± 3/5)
│   ├── Interactive Payoff Profile
│   ├── Multi-Leg Greeks Engine
│   └── Saliba Strategy Recommender
│
├── 📊 OI Bar Visualizer
│   ├── Quantsapp Horizontal Layout
│   └── Classic Vertical Layout
│
├── 🎯 OHL Momentum Scanner
│   ├── Live jugaad-data Engine
│   ├── Confluence Detector
│   └── Candlestick Chart Modal
│
├── 🔍 Technical Screeners
│   ├── Elder Impulse Pro Scanner
│   ├── Minervini VCP Screener
│   ├── High Momentum Scanner
│   └── Futures Positioning Quadrants
│
└── ⚙️ Backend Engines
    ├── Black-Scholes Greeks Engine
    ├── NSE Fetcher (jugaad-data + NSE v3)
    └── Strategist Engine (Saliba Ch. 1–8)
```

---

## 1. Option Strategy Workbench

### Live NSE Option Chain
- Real-time option chain fetched directly from NSE India for any F&O symbol and expiry
- Displays: Strike, CE/PE OI, Change in OI, Volume, IV, LTP, Bid/Ask
- ATM strike auto-detected and highlighted
- Click any row to add the contract as a leg in the workbench
- Supported symbols: 24 major NSE F&O assets

### Near-ATM Open Interest Concentration
![Strategy Builder](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/01_strategy_builder.png)

Located as a summary tab directly above the option chain:

| Feature | Detail |
|---------|--------|
| Call OI (ATM+3) | Total Call Open Interest in the ATM to ATM+3 resistance zone |
| Put OI (ATM+3) | Total Put Open Interest in the ATM to ATM-3 support zone |
| Near-ATM PCR | Real-time Put-Call Ratio with Bullish/Bearish/Neutral signal |
| OI Concentration Bar | Visual dual-color proportional bar |
| ATM Micro-Matrix | 7-row compact table with 1-click leg execution |
| Depth Toggle | Switch between ATM ± 3 and ATM ± 5 |

### Interactive Payoff Profile
- **SVG Payoff Curve** showing At Expiry, Today, and Target Date P&L
- **Target Expiration Slider**: Simulate time decay day-by-day
- **Spot Price Slider**: Stress-test from −10% to +10% underlying move
- **Breakeven Points**: Automatically computed and displayed

### Multi-Leg Greeks Engine
- Aggregate: Delta, Gamma, Theta, Vega, Rho across all legs
- Updates in real time as legs are added/removed/modified
- Per-leg Greeks displayed in the leg manager table

---

## 2. Quantsapp-Style OI Bar Visualizer

![Quantsapp OI Visualizer](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/02_quantsapp_oi_bars.png)

| Feature | Detail |
|---------|--------|
| Layout 1 | Horizontal Bars: Calls extend right, Puts extend left, strike in center |
| Layout 2 | Vertical Bars: Standard bar chart by strike |
| Mode 1 | Total OI: cumulative open interest per strike |
| Mode 2 | Change in OI: net new positions added today per strike |
| Max Pain | Strike with highest total OI (marked separately) |
| PCR | Aggregate Put-Call Ratio across all visible strikes |

**Use case:** Instantly identify major support walls (Put OI accumulation) and resistance walls (Call OI accumulation).

---

## 3. Live OHL Momentum Scanner

![OHL Scanner](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/03_ohl_momentum_scanner.png)

| Feature | Detail |
|---------|--------|
| Data Source | `jugaad-data` NSELive — authentic NSE tick data |
| Signals | Open=Low (Bullish) and Open=High (Bearish) |
| Tolerance | 0.25% mathematical threshold |
| Universe | 24 F&O symbols: 5 indices + 19 major equities |
| Confluence | 🔥 tag when spot + option both confirm same direction |
| Sort | By Change%, Volume, OI, or Confluence first |
| Filter | By signal type, symbol category |
| Export | 1-click → loads contract into Strategy Workbench |

### Candlestick Chart Modal
![Candlestick](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/04_strike_candlestick_chart.png)

| Feature | Detail |
|---------|--------|
| Engine 1 | Native SVG: 25 intraday candles, VWAP, EMA-9, volume bars |
| Engine 2 | TradingView widget for underlying spot chart |
| OHLC Reference | Dashed horizontal line at opening price |
| Color coding | Green candles (bullish close), Red candles (bearish close) |

---

## 4. Technical Screeners

### Elder Impulse Pro Scanner

| Feature | Detail |
|---------|--------|
| Indicators | EMA(13), MACD(12/26/9), ADX(14), DMI, Supertrend(3.0, 10) |
| Impulse Color | 🟢 Green (bullish), 🔴 Red (bearish), 🔵 Blue (neutral) |
| Universes | Nifty 50, Nifty 200, Midcap 100, Smallcap 100 |
| Timeframes | 1H, 4H, 1D, 1W |

### Minervini VCP Screener

| Feature | Detail |
|---------|--------|
| Template | 8-stage trend template (all conditions must pass) |
| VCP Detection | Progressive price and volume contraction pivots |
| Tearsheet | Full checklist drawer per stock |
| Backtest Lab | Historical VCP breakout simulation |

### High Momentum Scanner

| Feature | Detail |
|---------|--------|
| Step 1 | EMA Stack: 20 > 50 > 200 EMA |
| Step 2 | ADX(14) ≥ 20 (trending condition) |
| Step 3 | CRS vs Nifty 50 > 1.0 (outperformer) |
| Output | Target price, stop loss, CRS score |

### Futures Positioning Quadrants

| Signal | Condition |
|--------|-----------|
| Long Buildup | OI ↑ + Price ↑ |
| Short Buildup | OI ↑ + Price ↓ |
| Long Unwinding | OI ↓ + Price ↓ |
| Short Covering | OI ↓ + Price ↑ |

---

## Supported F&O Symbols

| Category | Symbols |
|----------|---------|
| **Indices** | NIFTY, BANKNIFTY, FINNIFTY, MIDCPNIFTY, SENSEX |
| **Banking** | HDFCBANK, ICICIBANK, SBIN, AXISBANK, KOTAKBANK |
| **IT** | TCS, INFY, HCLTECH, WIPRO |
| **Industrial** | RELIANCE, LT, M&M, MARUTI, TATAMOTORS, TATASTEEL |
| **Consumer** | ITC, BHARTIARTL, TITAN |
| **Finance** | BAJFINANCE |
| **Pharma** | SUNPHARMA |
