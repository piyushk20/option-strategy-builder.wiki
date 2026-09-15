# 🚀 Getting Started

This guide walks you through setting up the Elite Option Strategy Builder locally from scratch.

---

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| Python | 3.9+ (3.10+ recommended) | Used for FastAPI backend |
| Node.js | 18+ | Used for Vite + React frontend |
| npm | 8+ | Bundled with Node.js |
| Git | any | For cloning the repository |

---

## 1. Clone the Repository

```bash
git clone https://github.com/piyushk20/option-strategy-builder.git
cd option-strategy-builder
```

---

## 2. Backend Setup (FastAPI — Port 8005)

```bash
# Navigate to backend
cd backend

# Install Python dependencies
pip install -r requirements.txt
```

### Key Python Dependencies

| Package | Purpose |
|---------|---------|
| `fastapi` | Async REST API framework |
| `uvicorn` | ASGI server |
| `numpy`, `scipy` | Black-Scholes & Greeks computation |
| `jugaad-data` | Real-time NSE live data streaming |
| `pandas` | Data manipulation |
| `requests` | HTTP session management |

### Start the Backend

```bash
# From project root
python backend/main.py
```

The server starts on `http://127.0.0.1:8005`.

**Verify it works:**
```bash
curl http://127.0.0.1:8005/health
# Expected: {"status": "healthy"}
```

---

## 3. Frontend Setup (Vite + React — Port 5174)

```bash
# Navigate to frontend
cd frontend

# Install Node dependencies
npm install

# Start development server
npm run dev
```

The UI opens at `http://localhost:5174/`.

> The Vite dev server automatically **proxies** all `/api/*` requests to the FastAPI backend at port `8005` — no manual CORS configuration needed.

---

## 4. Verify Both Servers Are Running

| Server | URL | Expected |
|--------|-----|----------|
| Backend health | `http://127.0.0.1:8005/health` | `{"status":"healthy"}` |
| Frontend UI | `http://localhost:5174/` | Elite Option Strategy Builder loads |

---

## 5. NSE Session Notes

The backend fetches live data from NSE India using `jugaad-data`. NSE requires a **valid browser session cookie** on first access. If you receive `401` or empty option chain responses:

1. Open `https://www.nseindia.com` in your browser and browse any page.
2. Restart the backend — `jugaad-data`'s `NSELive()` will re-initialize the session automatically.

> This is a known NSE anti-bot measure. The backend handles session refresh automatically after the first successful page visit.

---

## 6. Configuration

No `.env` file is required for basic usage. All configuration is managed through:

| File | Purpose |
|------|---------|
| `backend/main.py` | FastAPI app, port, CORS, and endpoint registration |
| `frontend/vite.config.ts` | Proxy rules, dev server port |
| `backend/requirements.txt` | Python package pins |
| `frontend/package.json` | Node package pins |

---

## Common Issues

| Issue | Fix |
|-------|-----|
| Port 8005 already in use | Kill the existing process or change port in `main.py` and `vite.config.ts` |
| Empty option chain | Visit nseindia.com first to seed NSE cookie session |
| OHL scanner returns 0 results | Market hours only (NSE: 9:15 AM – 3:30 PM IST). OHL signals form at market open |
| Frontend shows "Failed to fetch" | Ensure the backend is running on port 8005 before starting frontend |
