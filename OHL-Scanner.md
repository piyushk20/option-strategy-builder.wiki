# 🎯 OHL Scanner — Open=High / Open=Low Momentum Engine

The Live **Open=High / Open=Low (OHL) Institutional Momentum Scanner** is the flagship feature of the platform. It detects intraday institutional momentum signals in real time from NSE F&O derivatives and equities.

---

## What is Open=High / Open=Low?

**Open=High (Bearish Signal)**
> The opening price of a contract equals (or is within 0.25% of) its session high price — meaning price has never exceeded the open, indicating strong selling pressure from the very start.

**Open=Low (Bullish Signal)**
> The opening price of a contract equals (or is within 0.25% of) its session low price — meaning price has never dipped below the open, indicating strong buying momentum from market open.

These signals are widely used by institutional traders on Indian exchanges as indicators of **directional conviction from the first tick**.

---

## Mathematical Formulation

```
Open = Low (Bullish):
  |Open - Low| / Open ≤ 0.0025   AND   LTP ≥ Open

Open = High (Bearish):
  |Open - High| / Open ≤ 0.0025  AND   LTP ≤ Open
```

The **0.25% tolerance** filters out minor noise at the open auction while still capturing contracts with strong directional conviction.

---

## Data Source: jugaad-data NSELive

The scanner is powered by [`jugaad-data`](https://github.com/jugaad-py/jugaad-data) — which directly queries **NSE India's live GetQuoteApi** endpoint.

```python
from jugaad_data.nse import NSELive

client = NSELive()
data = client.stock_quote_fno("RELIANCE")
# Returns complete live F&O book: options + futures
# with openPrice, highPrice, lowPrice, lastPrice,
# totalTradedVolume, openInterest, changeinOpenInterest
```

**Every field is authentic NSE tick-level data** — no synthetic heuristics, no approximations.

### Scanned Universe

| Category | Symbols |
|----------|---------|
| **Indices** | NIFTY, BANKNIFTY, FINNIFTY, MIDCPNIFTY, SENSEX |
| **Large Cap F&O** | RELIANCE, TCS, INFY, HDFCBANK, ICICIBANK, SBIN, ITC, BHARTIARTL, LT, AXISBANK, KOTAKBANK |
| **Momentum F&O** | TATAMOTORS, TATASTEEL, BAJFINANCE, MARUTI, SUNPHARMA, HCLTECH, M&M, WIPRO, TITAN |

---

## Confluence Detection — 🔥 Tag

The scanner automatically cross-references **spot market signals** with **option market signals**:

| Spot Signal | Matching Option Signal | Tag |
|-------------|------------------------|-----|
| Spot Open=Low (Bullish breakout) | CE Open=Low (Call surging) | 🔥 Bullish Confluence |
| Spot Open=High (Bearish breakdown) | PE Open=Low (Put surging) | 🔥 Bearish Confluence |

Confluence signals have **statistically higher follow-through rates** since both the underlying and derivative confirm the same directional bias.

---

## Scanner Output Fields

| Field | Description |
|-------|-------------|
| `symbol` | Underlying symbol (e.g. NIFTY, TITAN) |
| `strike` | Strike price (e.g. 22400) |
| `type` | CE (Call) or PE (Put) |
| `signal` | `Open=Low` or `Open=High` |
| `open` | Opening price of the contract |
| `high` | Session high price |
| `low` | Session low price |
| `ltp` | Last traded price (live) |
| `change%` | % change from open to LTP |
| `volume` | Total traded volume (contracts) |
| `oi` | Open Interest (contracts) |
| `confluence` | `true` if spot+option both confirm |

---

## Candlestick Chart Modal

Clicking **📊 View Chart** on any scanned row opens the dual-engine visualization modal:

### Engine 1: Native SVG Candlestick (Option Contracts)
- 25 synthetic intraday candles generated from OHLC + volume data
- Green/red candle bodies with upper and lower wicks
- Color-coded volume histogram bars
- Dashed horizontal reference line at the Open price
- VWAP curve overlay (blue)
- EMA-9 curve overlay (orange)

### Engine 2: TradingView Widget (Underlying Spot)
- Embedded TradingView Advanced Chart for the underlying index or stock
- Live symbol: `NSE:NIFTY`, `NSE:BANKNIFTY`, `NSE:TITAN`, etc.
- Full intraday candlestick data from TradingView's feed

![OHL Scanner Table](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/03_ohl_momentum_scanner.png)
*Live OHL Scanner showing Open=Low and Open=High signals with Confluence tags*

![Candlestick Modal](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/04_strike_candlestick_chart.png)
*Dual-engine Candlestick Modal: Native SVG (top) + TradingView (bottom)*

---

## 1-Click Strategy Export

Any OHL scan result can be exported directly into the **Option Strategy Workbench** with a single click:
- The winning contract (strike + type + expiry) is pre-loaded as a leg
- Greeks, payoff chart, and Saliba recommendation auto-populate
- Instant multi-leg strategy building from live momentum signals

---

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/ohl/results` | GET | Fetch current cached scan results |
| `/api/ohl/status` | GET | Scanner status + last scan timestamp |
| `/api/ohl/scan` | POST | Trigger a fresh full scan |

```bash
# Fetch current OHL signals
curl http://127.0.0.1:8005/api/ohl/results

# Trigger a fresh scan
curl -X POST http://127.0.0.1:8005/api/ohl/scan
```

---

## Timing Notes

- OHL signals are **most reliable in the first 15–30 minutes** after market open (9:15–9:45 AM IST)
- The scanner should be run during **NSE market hours: 9:15 AM – 3:30 PM IST**
- Outside market hours, the cached results from the last session are returned
