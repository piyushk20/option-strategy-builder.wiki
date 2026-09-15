# 🔍 Technical Screeners

The platform includes three institutional-grade technical screeners for equity selection, each grounded in published trading literature.

---

## 1. Elder Impulse Pro Scanner

**Based on:** Dr. Alexander Elder — *Trading for a Living* & *Come Into My Trading Room*

### What the Impulse System Does
The Elder Impulse System combines **trend direction** (EMA slope) with **momentum** (MACD Histogram slope) to classify each bar as:

| Bar Color | EMA Slope | MACD Hist Slope | Meaning |
|-----------|-----------|-----------------|---------|
| 🟢 Green | Rising | Rising | Strong Bullish Impulse — No Shorting |
| 🔴 Red | Falling | Falling | Strong Bearish Impulse — No Buying |
| 🔵 Blue | Mixed | Mixed | Neutral — Entry/Exit Window |

### Indicators Computed
| Indicator | Parameters | Purpose |
|-----------|-----------|---------|
| EMA | Period 13 | Trend direction filter |
| MACD Histogram | 12/26/9 | Momentum confirmation |
| ADX | Period 14 | Trend strength filter (≥ 25 = trending) |
| DMI (+DI / -DI) | Period 14 | Directional bias |
| Supertrend | Factor 3.0, ATR 10 | Noise-filtered trend band |

### Supported Universes
- Nifty 50
- Nifty 200
- Midcap 100
- Smallcap 100

### Supported Timeframes
- 1 Hour (1H)
- 4 Hours (4H)
- 1 Day (1D)
- 1 Week (1W)

### How to Use
1. Select **Universe** (e.g. Nifty 200)
2. Select **Timeframe** (e.g. 1D)
3. Click **Scan** — the scanner fetches OHLCV data and computes all indicators
4. Results show each stock's **impulse color** per timeframe with ADX, DMI, Supertrend status
5. Filter for **Green + ADX ≥ 25 + Supertrend Bullish** = highest conviction long setups

---

## 2. Minervini VCP Screener

**Based on:** Mark Minervini — *Trade Like a Stock Market Wizard* & *Think & Trade Like a Champion*

### What is a Volatility Contraction Pattern (VCP)?
A VCP forms when a stock in a strong uptrend consolidates in a series of **progressively tighter contractions** in price and volume — signaling institutional accumulation before a breakout.

### Minervini 8-Stage Trend Template

| Stage | Condition |
|-------|-----------|
| 1 | Current price > 200-day SMA |
| 2 | 200-day SMA is sloping upward (positive linear regression slope) |
| 3 | 150-day SMA > 200-day SMA |
| 4 | Current price > 150-day SMA |
| 5 | Current price > 50-day SMA |
| 6 | Current price ≥ 30% above 52-week low |
| 7 | Current price within 25% of 52-week high |
| 8 | 50-day SMA > 150-day SMA > 200-day SMA (EMA stack) |

Only stocks passing **all 8 stages** qualify for VCP pattern analysis.

### VCP Detection Algorithm
- Measures successive **price contraction pivots** (C1, C2, C3...)
- Each pivot must be smaller than the previous: `C(n) < C(n-1)`
- Volume must **dry up** progressively at each contraction
- Breakout pivot (entry) = price + volume surge from the final tight contraction

### Platform Features
- Interactive **Tearsheet Drawer**: Full VCP checklist with stage pass/fail markers
- **Backtest Lab**: Historical simulation of VCP breakout entries on NSE equities
- **Regression Slope Validation**: SMA slope computed via linear regression (not simple delta)
- Supported Universe: NSE 500 stocks

---

## 3. High Momentum Stock Scanner

**Based on:** Dhan's 3-Step Momentum Checklist + Zerodha Research

### The 3-Step Filter

**Step 1: EMA Stack Alignment**
```
20 EMA > 50 EMA > 200 EMA
```
Confirms the stock is in a strong multi-timeframe uptrend.

**Step 2: Trend Strength (ADX)**
```
Wilder's ADX(14) ≥ 20
```
Eliminates ranging, choppy stocks. ADX ≥ 20 means a trending condition exists.

**Step 3: Comparative Relative Strength (CRS)**
```
CRS = (Stock Return / NIFTY 50 Return) over trailing 12 months
```
Stocks must outperform Nifty 50 to qualify. CRS > 1.0 = outperformer.

### Output
For each qualifying stock:
| Field | Description |
|-------|-------------|
| CRS Score | Relative strength vs Nifty 50 |
| ADX | Current ADX(14) value |
| EMA Stack | Pass/Fail status |
| ATH Distance | % below all-time high |
| Target | Minervini-style price target (ATH projection) |
| Stop Loss | Below 50-EMA or recent pivot low |

---

## 4. Futures Positioning Quadrants

### Classification Logic

The platform classifies every NSE F&O futures contract into one of 4 quadrants:

| Quadrant | OI Change | Price Change | Interpretation |
|----------|-----------|--------------|----------------|
| 🟢 **Long Buildup** | Rising | Rising | Fresh longs — Bullish |
| 🔴 **Short Buildup** | Rising | Falling | Fresh shorts — Bearish |
| 🟡 **Long Unwinding** | Falling | Falling | Longs exiting — Mildly Bearish |
| 🟡 **Short Covering** | Falling | Rising | Shorts covering — Mildly Bullish |

### Data Source
- Real-time from NSE India's futures OI data via `nse_fetcher.py`
- Updates every 5 minutes during market hours

### How to Use
- Filter for **Long Buildup** stocks + their near-ATM Calls → bullish option setups
- Filter for **Short Buildup** stocks + their near-ATM Puts → bearish option setups
- Short Covering + OHL Open=Low on the stock → high-conviction call entry

---

## 5. OI Bar Visualizer (Quantsapp-Style)

The **Open Interest Bar Chart** provides strike-by-strike visualization of Call and Put positioning.

### Layout Modes

**Horizontal (Quantsapp-style):**
- Calls extend to the right from center
- Puts extend to the left from center
- Strike price displayed at center
- Visual identification of max pain and support/resistance walls

**Vertical (Classic):**
- Standard bar chart with strike on X-axis
- Call OI and Put OI as stacked or grouped bars

### Metrics Available
- **Total OI**: Cumulative open interest per strike
- **Change in OI**: Net new positions added/removed today
- **PCR (Put-Call Ratio)**: Across all strikes or near-ATM only

![Quantsapp OI Visualizer](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/02_quantsapp_oi_bars.png)
*Quantsapp-style horizontal Call vs Put OI bars — identify support and resistance at a glance*
