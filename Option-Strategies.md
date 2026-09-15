# 📚 Option Strategies — Anthony Saliba Institutional Framework

The platform natively encodes the complete **Anthony J. Saliba** spreads curriculum from *Option Spread Strategies: Trading Up, Down, and Sideways Markets* (Bloomberg Press).

---

## Chapter 1: Covered-Write & Buy-Write

The Covered-Write (or Buy-Write) is the foundation of equity income generation with options.

**Structure:** Long 100 shares + Short 1 OTM Call

**Key Metrics Computed by Platform:**
| Metric | Formula |
|--------|---------|
| Return to Call | `(Call Premium + Strike - Stock Price) / Stock Price` |
| Return to Unchanged | `Call Premium / Stock Price` |
| Downside Protection | `Call Premium / Stock Price` |

**Saliba Management Rules (encoded):**
- Roll short call diagonally when stock approaches strike
- Buy back short call at 20% of premium received
- Defensive unwind when stock drops > 8% from entry

---

## Chapter 2: Vertical Spreads & Box Spread Parity

### Bull Call Spread (Debit)
**Structure:** Long lower-strike Call + Short higher-strike Call (same expiry)
- Max Profit = Strike Width − Net Debit
- Breakeven = Long Strike + Net Debit

### Bear Put Spread (Debit)
**Structure:** Long higher-strike Put + Short lower-strike Put (same expiry)
- Max Profit = Strike Width − Net Debit

### Bull Put Spread (Credit) / Bear Call Spread (Credit)
**Structure:** Short near-strike + Long farther OTM (same side)
- Max Profit = Net Credit received

### Box Spread Arbitrage Detection
The platform computes **European Box Spread Parity** in real time:
```
Box Value = (Call Debit Spread) + (Put Debit Spread)
          = Higher Strike - Lower Strike (at fair value)

Arbitrage exists when:
  Box Market Price ≠ PV(Strike Spread) = Strike Width / (1 + r × T)
```

---

## Chapter 3: Collars & Reverse-Collars

### Classic Equity Collar (Protective)
**Structure:** Long Stock + Long Put (K₁) + Short Call (K₂)
**Synthetic Equivalent:** Bull Call Spread (K₁–K₂)

### Speculative Bearish Collar (No Stock)
**Structure:** Long OTM Put (K₁) + Short OTM Call (K₂)
- Zero-theta breakdown setup
- Profit if stock falls below K₁ − Net Debit

### Bullish Reverse-Collar (IV Skew Exploitation)
**Structure:** Long OTM Call (K₂) + Short OTM Put (K₁)
- Exploits high IV in OTM Puts (put skew) to finance Call purchase
- Can be entered for net credit in high-skew environments

### Reverse-Collar Hedge (Short Stock Protection)
**Structure:** Short Stock + Long Call (K₂) + Short Put (K₁)
**Synthetic Equivalent:** Bear Put Spread

### Saliba Dynamic Adjustment Playbooks
The platform encodes **trigger-based management rules**:

| Trigger | Action |
|---------|--------|
| `on_target_reached` | Close entire position or roll short strike up |
| `on_adverse_drop` | Roll protective put up to lock in gains |
| `on_upside_breakout` | Remove short call cap or switch to bull call spread |
| `on_support_threatened` | Add another put layer or convert to butterfly |
| `on_stalled_consolidation` | Sell calendar spread to collect additional theta |

---

## Chapter 4: Straddles & Strangles

### Long Straddle (Volatility Long)
**Structure:** Long ATM Call + Long ATM Put (same strike, same expiry)
- Profit when: `|Underlying Move| > Total Premium Paid`
- Best entered when IV is low and a large move is expected

### Short Straddle (Volatility Short / Max Pain)
**Structure:** Short ATM Call + Short ATM Put
- Max Profit = Total Premium Collected (at exact ATM at expiry)
- Best at Max Pain price, in low-movement consolidation zones

### Long/Short Strangle
**Structure:** OTM Call + OTM Put at different strikes
- Cheaper than straddle but requires larger underlying move to profit

**Saliba Dual-Side Stop Loss Discipline:**
> If the underlying moves to either breakeven on either wing → close the entire position immediately. Never add to a losing straddle.

---

## Chapter 5: Butterflies & Condors

### Long Butterfly
**Structure:** Long lower Call + Short 2× middle Call + Long upper Call
- Max Profit at middle strike at expiry
- Used for pinning at Max Pain

### Iron Butterfly
**Structure:** Short ATM Call + Short ATM Put + Long OTM Call wing + Long OTM Put wing
- All short strikes at ATM, wings define max risk

### Long Condor
**Structure:** Bull Call Spread + Bear Call Spread (adjacent, non-overlapping wings)
- Wider profit zone than butterfly, lower max profit

### Iron Condor
**Structure:** Short OTM Call spread + Short OTM Put spread (symmetric)
- Delta-neutral range trade
- Profit zone = between short strikes at expiry

---

## Chapter 6: Calendar Time Spreads

**Structure:** Short near-term option + Long far-term option (same strike)

**Core Principle:** Exploit term structure — near-term theta decay is faster than far-term decay.

**Jelly Roll Parity (Intermonth Arbitrage):**
```
Jelly Roll = Long Call (Near) - Short Put (Near) - Long Call (Far) + Short Put (Far)
           = PV(Far Strike) - PV(Near Strike)
```

**Early Arrival Syndrome:** When the underlying arrives at the strike before expected → near-term option loses its theta edge. Saliba's fix: immediately roll to a wider strike or diagonal.

---

## Chapter 7: Front Ratio Spreads

### 1×2 Call Ratio Spread
**Structure:** Long 1 lower Call + Short 2 upper Calls
- Contratrend: profit if underlying stays below upper short strike
- Risk: unlimited upside above upper strike (requires active delta management)

### 2×3 Call Ratio Spread
**Structure:** Long 2 lower Calls + Short 3 upper Calls
- Higher leverage, wider profit zone
- Used when IV is high (short legs receive fat premium)

**Accelerating Short Delta Management:**
> When delta reaches −0.50 on the aggregate position → buy back one short leg to cap risk. Convert the remaining into a defined-risk butterfly.

---

## Chapter 8: Volatility Ratio Backspreads

### 1×2 Call Backspread (Bullish Volatility)
**Structure:** Short 1 lower Call + Long 2 higher Calls
- Profit: large upside move OR time decay if market falls (short call expires worthless)
- The "Danger Zone": between the short strike and upper long strikes

### 1×2 Put Backspread (Bearish Volatility)
**Structure:** Short 1 higher Put + Long 2 lower Puts
- Profit: large downside crash OR if market rallies above short put
- Back-door Put structure for low-cost crash protection

**Delta Expansion in Backspreads:**
> As the market moves toward the long wing, the position's delta expands aggressively — effectively creating a self-reinforcing position in a trending market.

---

## Using the Strategy Workbench

1. **Select Symbol + Expiry** in the top bar
2. **Browse the Option Chain** — click any strike to add it as a leg
3. **Configure each leg**: Buy/Sell, quantity (lots), premium override
4. **Click "Get Recommendation"** → Saliba engine identifies the optimal spread
5. **View Payoff Chart**: SVG P&L curve showing At Expiry, Today, and Target Date
6. **Stress Test**: Use sliders to simulate time decay and spot price moves

![Strategy Builder](https://raw.githubusercontent.com/piyushk20/option-strategy-builder/master/screenshots/01_strategy_builder.png)
*The full Strategy Workbench with live option chain, leg manager, and payoff profile.*
