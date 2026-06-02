# Lesson 32 — FOMO, Revenge Trading, Overtrading

## These Are Not Personality Flaws

FOMO, revenge trading, and overtrading are predictable responses to market stimuli. They happen to every trader. The difference between professionals and amateurs is not that professionals don't feel them — it's that professionals have systems that prevent acting on them.

---

## FOMO (Fear of Missing Out)

### What It Looks Like
- Nifty gaps up 1.5% at open. You had no planned trade. You buy anyway because "it's going up."
- A stock you've been watching rallies 8% in 2 days. You buy at the top because you don't want to miss the rest.
- You see someone on Twitter/Telegram posting gains. You buy the same stock without analysis.

### Why It Happens
The brain's reward system fires when it sees others gaining. The pain of missing a gain is psychologically similar to the pain of losing money. This irrational equivalence drives FOMO.

### The Damage
FOMO trades are entered at poor levels (extended, not at support), with no proper setup, often late in a move, with no defined stop-loss.

### The Fix
1. **Written watchlist with planned entries:** If a stock is on your watchlist with a specific entry price, you can only buy at or below that price. No improvisation.
2. **"There's always another trade":** Markets open every day. Missing one trade is irrelevant over a career.
3. **Calculate the expected R:R of the FOMO trade:** Buying Nifty 1.5% above yesterday's close, with where your stop would need to go, often yields 1:0.5 R:R. Math kills FOMO instantly.

---

## Revenge Trading

### What It Looks Like
- You take a loss of ₹2,000 on a Nifty trade
- Immediately you take another trade, larger size, "to get it back"
- This trade also loses (₹4,000)
- You take yet another trade, even larger...

### Why It Happens
Loss aversion + wounded ego. The brain treats losses as threats. Fight response kicks in: "I need to win this back." The goal shifts from "execute my plan" to "recover the loss," which is a completely different (and losing) objective.

### The Damage
Revenge trades are typically oversized, poorly defined, entered at bad levels, and held past logical stops. One revenge spiral can erase a week of disciplined trading.

### The Fix
1. **Daily loss limit (Lesson 29):** Once hit, you are physically done for the day. The decision is made before the emotional state occurs.
2. **Walk away protocol:** After any loss, step away from the screen for 15 minutes. No exceptions. Trades that exist in the next 15 minutes will still exist after your break.
3. **Log the emotional state:** In your journal, note "felt urge to revenge trade after ₹2,000 loss." Recognition builds awareness.

---

## Overtrading

### What It Looks Like
- Taking 15 trades in a day when your strategy typically gives 2–3 quality setups
- Entering trades that "almost" meet your criteria
- Trading out of boredom

### Why It Happens
Trading feels like action, and action feels like progress. Waiting feels uncomfortable. The screen is designed to engage you — price movement is stimulating.

### The Damage
The 12 extra trades per day that don't meet criteria have negative or zero expectancy. They generate fees. They consume mental energy, which degrades decisions on the legitimate setups that do appear.

### The Fix
1. **Define your setups precisely.** If you can answer yes/no to your checklist, there's no ambiguity about what qualifies. Trades that don't meet the checklist are not trades.
2. **Limit to N trades per day** (e.g., max 3 intraday trades per day). After 3 trades, screen is off.
3. **Track "no-trade" days:** A day where you waited and found no qualifying setup is a win, not a failure. Log it as such.

---

## Cognitive Biases That Kill Traders

### Confirmation Bias
Seeking information that confirms your existing position. Once you're long, you find bullish news and ignore bearish signals.

**Fix:** Before entering, write down what would make you wrong. Then actively look for those signals.

### Loss Aversion (Prospect Theory)
Losses hurt ~2.5× more than equivalent gains feel good. This causes holding losers too long (don't want to crystallize the pain) and cutting winners too early (lock in the gain before it disappears).

**Fix:** Predefined exits for both profit AND loss before entry. Exit is automatic, not a decision at the moment of emotion.

### Recency Bias
Overweighting recent events. After 3 wins: overconfident. After 3 losses: abandon strategy.

**Fix:** Journal over 30+ trades. Use rolling metrics (last 30 trades), not last 3.

### Anchoring
Anchoring expectations to your entry price. "I'll sell at breakeven" regardless of whether the current market structure supports that level.

**Fix:** Ignore your entry price when making exit decisions. Ask: "If I didn't own this, would I buy it here?" If no, exit.

---

## The Pre-Trade Checklist (Prevents All of the Above)

```
Before every trade, answer out loud or in writing:

1. Is this setup in my written trading plan? (FOMO filter)
2. What is the entry? What is the stop? What is the target?
3. What is the R:R? Is it ≥ 1:2?
4. What is my position size (1-2% risk rule applied)?
5. What would make this trade WRONG? (confirmation bias filter)
6. Am I entering because of FOMO or because of a setup? (honest check)
7. Have I had a loss in the last hour? (revenge trade filter)

If any answer is "I don't know" or "because price is moving" → DO NOT ENTER.
```

---

## Programmer Angle

```python
# Bias detection system — log emotional state alongside trades
# Over time, this reveals correlation between emotional states and performance

import csv
from datetime import datetime
from enum import Enum

class EmotionalState(Enum):
    CALM = "calm"
    ANXIOUS = "anxious"
    EXCITED = "excited"
    FRUSTRATED = "frustrated"
    OVERCONFIDENT = "overconfident"
    FOMO = "fomo"
    REVENGE = "revenge"

class BiasTracker:
    def __init__(self, csv_path="bias_journal.csv"):
        self.csv_path = csv_path
    
    def log_trade(self, instrument, direction, entry, stop, target,
                  pre_trade_state: EmotionalState, was_in_plan: bool):
        row = {
            'datetime': datetime.now().isoformat(),
            'instrument': instrument,
            'direction': direction,
            'entry': entry,
            'stop': stop,
            'target': target,
            'rr': round((target - entry) / (entry - stop), 2),
            'emotional_state': pre_trade_state.value,
            'in_plan': was_in_plan,
        }
        
        # Warn on high-risk states
        high_risk_states = [EmotionalState.FOMO, EmotionalState.REVENGE, EmotionalState.FRUSTRATED]
        if pre_trade_state in high_risk_states:
            print(f"⚠  WARNING: You are in {pre_trade_state.value} state.")
            print("Consider: Is this trade truly in your plan, or is it emotional?")
            confirm = input("Type 'yes' to proceed, anything else to cancel: ")
            if confirm.strip().lower() != 'yes':
                print("Trade cancelled. Good discipline.")
                return None
        
        with open(self.csv_path, 'a', newline='') as f:
            writer = csv.DictWriter(f, fieldnames=row.keys())
            writer.writerow(row)
        
        return row
    
    def analyze_bias_performance(self):
        """Show P&L correlation with emotional state"""
        import pandas as pd
        df = pd.read_csv(self.csv_path)
        
        if 'pnl_r' not in df.columns:
            print("Add pnl_r column after closing trades to enable analysis")
            return
        
        by_state = df.groupby('emotional_state')['pnl_r'].agg(['mean', 'count']).round(3)
        print("=== PERFORMANCE BY EMOTIONAL STATE ===")
        print(by_state.sort_values('mean', ascending=False))
        
        by_plan = df.groupby('in_plan')['pnl_r'].mean().round(3)
        print("\n=== IN-PLAN vs OFF-PLAN ===")
        print(by_plan)

# Usage: before every trade
tracker = BiasTracker()
# tracker.log_trade("BANKNIFTY", "long", 48000, 47800, 48400, EmotionalState.CALM, was_in_plan=True)
```

This gives you hard data on whether FOMO trades cost you money — not intuition, actual numbers. After 50 trades, you'll see your own bias pattern clearly.

---

**Previous:** [Lesson 31 — Why Traders Lose](31-why-traders-lose.md)
**Next:** [Lesson 33 — Process Mindset](33-process-mindset.md)
