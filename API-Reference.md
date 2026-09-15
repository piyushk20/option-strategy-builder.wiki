# 🌐 API Reference

Complete documentation for all FastAPI backend endpoints. The backend runs on `http://127.0.0.1:8005`.

---

## Health Check

### `GET /health`
Returns backend status.

**Response:**
```json
{"status": "healthy"}
```

---

## Option Chain Endpoints

### `GET /api/nse/chain`
Fetch the complete live option chain for a symbol and expiry.

**Query Parameters:**

| Parameter | Type | Required | Example |
|-----------|------|----------|---------|
| `symbol` | string | ✅ | `NIFTY` |
| `expiry` | string | ✅ | `26-Sep-2024` |

**Example Request:**
```bash
curl "http://127.0.0.1:8005/api/nse/chain?symbol=NIFTY&expiry=26-Sep-2024"
```

**Response Schema:**
```json
{
  "symbol": "NIFTY",
  "underlyingValue": 24850.5,
  "expiry": "26-Sep-2024",
  "atm": 24850,
  "strikes": [
    {
      "strike": 24800,
      "ce": {
        "openInterest": 125400,
        "changeinOpenInterest": 3200,
        "totalTradedVolume": 45000,
        "impliedVolatility": 12.5,
        "lastPrice": 120.5,
        "delta": 0.48,
        "gamma": 0.002,
        "theta": -8.5,
        "vega": 42.3
      },
      "pe": { ... }
    }
  ]
}
```

---

## OI Analytics Endpoints

### `GET /api/nse/oi-spurts`
Returns contracts with the highest single-session OI addition (fresh position buildup leaders).

**Example Request:**
```bash
curl "http://127.0.0.1:8005/api/nse/oi-spurts"
```

**Response:**
```json
[
  {
    "symbol": "BANKNIFTY",
    "strike": 50000,
    "type": "CE",
    "oiChange": 245000,
    "oiChangePct": 180.5,
    "ltp": 45.5,
    "volume": 890000
  }
]
```

---

### `GET /api/nse/change-in-oi`
Returns the change-in-OI ranking for the current session.

```bash
curl "http://127.0.0.1:8005/api/nse/change-in-oi"
```

---

### `GET /api/nse/futures-buildup`
Returns all F&O futures contracts classified into positioning quadrants.

```bash
curl "http://127.0.0.1:8005/api/nse/futures-buildup"
```

**Response:**
```json
[
  {
    "symbol": "RELIANCE",
    "futuresPrice": 3045.5,
    "priceChange": 1.8,
    "oiChange": 12500,
    "signal": "Long Buildup"
  }
]
```

**Signal Values:** `Long Buildup` | `Short Buildup` | `Long Unwinding` | `Short Covering`

---

## OHL Scanner Endpoints

### `GET /api/ohl/results`
Returns the current cached OHL scan results.

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `universe` | string | `all` | Filter universe: `indices`, `equities`, `all` |
| `signal` | string | `all` | Filter signal: `open_low`, `open_high`, `all` |

**Example:**
```bash
curl "http://127.0.0.1:8005/api/ohl/results?signal=open_low&universe=indices"
```

**Response:**
```json
{
  "scan_time": "2024-09-26T09:22:15",
  "total_signals": 47,
  "results": [
    {
      "symbol": "NIFTY",
      "strike": 24800,
      "type": "CE",
      "signal": "Open=Low",
      "open": 115.0,
      "high": 165.5,
      "low": 115.0,
      "ltp": 152.0,
      "change_pct": 32.17,
      "volume": 125000,
      "oi": 890000,
      "confluence": true
    }
  ]
}
```

---

### `GET /api/ohl/status`
Returns the scanner's current status and timing.

```bash
curl "http://127.0.0.1:8005/api/ohl/status"
```

**Response:**
```json
{
  "status": "ready",
  "last_scan": "2024-09-26T09:22:15",
  "total_symbols_scanned": 24,
  "scan_duration_seconds": 3.8
}
```

---

### `POST /api/ohl/scan`
Triggers a fresh full OHL scan across all configured symbols.

```bash
curl -X POST http://127.0.0.1:8005/api/ohl/scan
```

**Response:**
```json
{
  "status": "scan_started",
  "message": "Fresh scan initiated across 24 symbols"
}
```

---

## Strategy Endpoints

### `POST /api/nse/recommend`
Get an Anthony Saliba strategy recommendation for a given market view.

**Request Body:**
```json
{
  "symbol": "NIFTY",
  "expiry": "26-Sep-2024",
  "view": "bullish",
  "risk_tolerance": "medium",
  "underlyingPrice": 24850,
  "legs": []
}
```

**Response:**
```json
{
  "strategy": "Bull Call Spread",
  "chapter": "Ch. 2 — Verticals & Box Spread Parity",
  "legs": [
    {"type": "CE", "strike": 24800, "action": "BUY", "qty": 1},
    {"type": "CE", "strike": 25000, "action": "SELL", "qty": 1}
  ],
  "maxProfit": 4500,
  "maxLoss": 1500,
  "breakeven": 24915,
  "greeks": {
    "delta": 0.28,
    "gamma": 0.0012,
    "theta": -4.2,
    "vega": 18.5
  }
}
```

---

### `POST /api/payoff`
Compute the P&L payoff curve for a multi-leg position.

**Request Body:**
```json
{
  "symbol": "NIFTY",
  "underlyingPrice": 24850,
  "legs": [
    {
      "strike": 24800,
      "type": "CE",
      "action": "BUY",
      "premium": 120.5,
      "qty": 50,
      "expiry": "26-Sep-2024"
    },
    {
      "strike": 25000,
      "type": "CE",
      "action": "SELL",
      "premium": 60.0,
      "qty": 50,
      "expiry": "26-Sep-2024"
    }
  ],
  "targetDate": "2024-09-20",
  "targetPrice": 25100
}
```

**Response:**
```json
{
  "payoffCurve": [
    {"price": 24000, "pnlAtExpiry": -3025, "pnlToday": -1200},
    {"price": 24800, "pnlAtExpiry": -3025, "pnlToday": -800},
    {"price": 24915, "pnlAtExpiry": 0, "pnlToday": 200},
    {"price": 25000, "pnlAtExpiry": 4975, "pnlToday": 3100},
    {"price": 26000, "pnlAtExpiry": 4975, "pnlToday": 3100}
  ],
  "greeks": {
    "delta": 0.28,
    "gamma": 0.0012,
    "theta": -4.2,
    "vega": 18.5,
    "rho": 0.05
  },
  "maxProfit": 4975,
  "maxLoss": 3025,
  "breakeven": 24915
}
```

---

## Error Responses

All endpoints return standard HTTP errors:

| Code | Meaning |
|------|---------|
| `200` | Success |
| `400` | Bad Request — invalid parameters |
| `404` | Symbol or expiry not found |
| `429` | NSE rate limit hit — retry after 5 seconds |
| `503` | NSE session expired — restart backend or refresh NSE session |
