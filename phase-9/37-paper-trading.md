# Lesson 37 — Paper Trading Framework

## What Paper Trading Is and Isn't

**Paper trading** = simulated trading with virtual money under real market conditions.

**What it is:**
- Practice executing your plan in real time without financial risk
- Testing psychological responses to real price movements
- Validating your backtested strategy on live data (forward test)

**What it isn't:**
- A guaranteed predictor of live performance (emotions change everything)
- A replacement for live trading (execution differences, slippage, fills)
- Worth doing sloppily — if you don't treat it seriously, the data is worthless

**The cardinal rule of paper trading:** Treat every paper trade as if it's real money. No "let me see what happens" trades. No skipping the stop-loss "because it's not real." If you're not practicing discipline, you're not practicing anything.

---

## Paper Trading on TradingView

TradingView has a built-in paper trading mode.

1. Open any chart
2. Bottom left panel → "Paper trading" → Toggle to active
3. Set starting virtual capital (set to your intended real capital — don't use ₹10 crores "for fun")
4. Place trades exactly as you would in real life
5. Review P&L in TradingView's broker panel

**Limitation:** TradingView paper trading uses market orders that fill at exact bid/ask, which is better than real execution. Add manual slippage: if your fill was ₹500, record it as ₹500.50 (assume 0.1% slippage).

---

## Paper Trading on Sensibull

Sensibull (sensibull.com) has an options paper trading feature specifically designed for Indian F&O.

- Simulates Nifty/BankNifty options in real time
- Shows your Greeks, P&L, breakeven
- Free tier available
- Best for practicing iron condors and spreads before live trading

---

## The Paper Trading Protocol

### Phase 1: Pure Observation (Week 1–2)
- No trades at all
- Watch the market for 2 full weeks
- Note: what would you have traded? At what entry? What happened?
- Log these "hypothetical" observations
- Goal: Build pattern recognition without financial pressure

### Phase 2: Minimal Paper Trading (Week 3–6)
- Start paper trading your 2 primary setups only
- Max 2 trades per day
- Log every trade with full details (Lesson 34 journal format)
- Weekly review: are you following your plan?
- Goal: Validate setup execution

### Phase 3: Full Paper Trading (Month 2–3)
- Trade your full plan as if real money
- Use exact position sizing (1% risk rule)
- Apply all filters, all loss limits
- Goal: 6 weeks of positive results before going live

### Phase 4: Graduation Checklist (Before Going Live)
See Lesson 38.

---

## Common Paper Trading Mistakes

### Mistake 1: Paper trading with oversized positions
Using ₹10 crore virtual capital when you'll trade with ₹3 lakh. Results don't translate.

**Fix:** Set virtual capital = exact amount you'll trade live.

### Mistake 2: Not applying loss limits
"It's paper money, let me see how bad this can get." This trains the wrong behavior.

**Fix:** Apply daily loss limit even on paper. When hit, log off the charts. Actually close the platform.

### Mistake 3: Retroactive "I would have taken that trade"
After seeing price move, claiming you would have bought at the low.

**Fix:** You must log the trade BEFORE the outcome is known, not after.

### Mistake 4: Taking more trades than your plan allows
"It's paper, let me try this other setup." Trains overtrading.

**Fix:** Max N trades per day as in your real plan.

---

## What Successful Paper Trading Looks Like

After 6 weeks of disciplined paper trading, you should have:
- 50+ trades logged
- Journal with win rate, avg R, expectancy
- At least 4 of 6 weeks with positive R outcome
- Consistent process scores (> 4.5/6 average)
- Evidence that your plan was followed (not improvised)

**Only if ALL of these are true** → proceed to Lesson 38 (going live).

---

## Bridging Paper to Live: The Psychology Gap

Paper trading doesn't simulate two things:
1. **Real financial loss**: Seeing ₹2,000 actually leave your account feels different from seeing a virtual number change
2. **Urgency**: Real trades have time pressure that paper trades don't

**To bridge this gap:**
- Start live trading with smallest possible size (even ₹5,000 total exposure)
- The goal of the first month live is not profit — it is executing your plan with real money
- Gradually increase size as you demonstrate the same discipline as paper trading

---

## Programmer Angle

```python
# Paper trade tracker — logs hypothetical trades in real time
# Run this during live market hours. Enter trades as you spot them.

import csv
import json
from datetime import datetime
from pathlib import Path

class PaperTrader:
    def __init__(self, capital=300000, log_path="paper_trades.csv"):
        self.capital = capital
        self.log_path = log_path
        self.risk_pct = 0.01
        self.open_trades = {}
        self.closed_trades = []
        self._init_log()
    
    def _init_log(self):
        path = Path(self.log_path)
        if not path.exists():
            with open(path, 'w', newline='') as f:
                writer = csv.writer(f)
                writer.writerow([
                    'id', 'datetime', 'instrument', 'direction', 'setup',
                    'entry', 'stop', 'target', 'units', 'risk_inr',
                    'exit', 'exit_datetime', 'pnl_inr', 'pnl_r',
                    'exit_reason', 'process_score', 'notes'
                ])
    
    def enter(self, instrument, direction, setup, entry, stop, target,
              process_score=None, notes=""):
        risk_per_unit = abs(entry - stop)
        units = int((self.capital * self.risk_pct) / risk_per_unit)
        
        trade_id = f"{instrument}_{datetime.now().strftime('%H%M%S')}"
        self.open_trades[trade_id] = {
            'id': trade_id, 'datetime': datetime.now().isoformat(),
            'instrument': instrument, 'direction': direction, 'setup': setup,
            'entry': entry, 'stop': stop, 'target': target, 'units': units,
            'risk_inr': round(units * risk_per_unit, 2),
            'process_score': process_score, 'notes': notes
        }
        print(f"PAPER ENTRY [{trade_id}]: {direction.upper()} {units} {instrument} @ ₹{entry}")
        print(f"  Stop: ₹{stop} | Target: ₹{target} | Risk: ₹{units * risk_per_unit:.0f}")
        return trade_id
    
    def exit(self, trade_id, exit_price, reason="manual"):
        if trade_id not in self.open_trades:
            print(f"Trade {trade_id} not found"); return
        
        t = self.open_trades.pop(trade_id)
        pnl = (exit_price - t['entry']) * t['units'] * (1 if t['direction'] == 'long' else -1)
        pnl_r = round(pnl / t['risk_inr'], 2) if t['risk_inr'] != 0 else 0
        
        t.update({'exit': exit_price, 'exit_datetime': datetime.now().isoformat(),
                  'pnl_inr': round(pnl, 2), 'pnl_r': pnl_r, 'exit_reason': reason})
        self.closed_trades.append(t)
        
        with open(self.log_path, 'a', newline='') as f:
            writer = csv.DictWriter(f, fieldnames=t.keys())
            writer.writerow(t)
        
        symbol = "✓" if pnl > 0 else "✗"
        print(f"{symbol} EXIT [{trade_id}]: ₹{exit_price} | P&L: ₹{pnl:.0f} ({pnl_r:+.2f}R)")
    
    def summary(self):
        import pandas as pd
        df = pd.read_csv(self.log_path)
        if df.empty: return
        
        wins = df[df['pnl_r'] > 0]
        print(f"Trades: {len(df)} | Win rate: {len(wins)/len(df)*100:.1f}%")
        print(f"Total R: {df['pnl_r'].sum():.2f} | Avg R: {df['pnl_r'].mean():.2f}")
        print(f"Best: {df['pnl_r'].max():.2f}R | Worst: {df['pnl_r'].min():.2f}R")

# Usage during market hours:
# pt = PaperTrader(capital=300000)
# tid = pt.enter("BANKNIFTY", "long", "VWAP_pullback", 48200, 48000, 48600, process_score=5)
# pt.exit(tid, 48580, reason="target_hit")
# pt.summary()
```

This creates a persistent, analyzable paper trading log. After 50 trades, run `pt.summary()` and import into your journal analysis from Lesson 34.

---

**Previous:** [Lesson 36 — Backtesting](36-backtesting.md)
**Next:** [Lesson 38 — Going Live Checklist](38-going-live.md)
