# Lesson 29 — Drawdown Management

## What Drawdown Is

Drawdown = the peak-to-trough decline in your account value.

```
Account value:
  ₹1,00,000 (peak)
  ₹95,000
  ₹90,000 (current trough)

Drawdown = (1,00,000 - 90,000) / 1,00,000 = 10%
```

Drawdown is **inevitable.** Every trader, every strategy, every time period has drawdown. The question is not "how do I avoid drawdown" but "how do I manage it so it doesn't end my trading career."

---

## The Asymmetry of Losses (Critical Math)

Recovering from a loss requires a proportionally larger gain.

```python
def recovery_needed(loss_pct):
    return (1 / (1 - loss_pct/100) - 1) * 100

print(f"10% loss → need {recovery_needed(10):.1f}% gain to recover")   # 11.1%
print(f"20% loss → need {recovery_needed(20):.1f}% gain to recover")   # 25.0%
print(f"30% loss → need {recovery_needed(30):.1f}% gain to recover")   # 42.9%
print(f"50% loss → need {recovery_needed(50):.1f}% gain to recover")   # 100.0%
print(f"70% loss → need {recovery_needed(70):.1f}% gain to recover")   # 233.3%
```

A 50% drawdown requires a 100% gain just to get back to even. This is why **protecting capital is more important than making profits.**

---

## Maximum Acceptable Drawdown Rules

Define your maximum drawdown limits before you start trading:

### Personal Daily Loss Limit
Stop trading for the day if you lose more than N% of your capital.

**Recommended:** 2–3% daily loss limit.

```
Capital: ₹1,00,000
Daily loss limit: 2% = ₹2,000

If you lose ₹2,000 in the day → close all positions, stop trading for that day.
No exceptions. No "one more trade to recover."
```

### Personal Weekly Loss Limit
Stop trading for the week if you lose more than N%.

**Recommended:** 5% weekly loss limit.

### Personal Monthly Loss Limit
Reduce position sizes if you lose more than N% in a month.

**Recommended:** 10% monthly loss limit → cut position sizes by 50% until recovered.

---

## The Tilt Spiral

"Tilt" is borrowed from poker — the state of emotional, irrational trading that follows losses.

```
Sequence:
1. Take a valid loss (-1%)
2. Take another valid loss (-1%)
3. Frustration builds
4. Take a poorly-defined trade to "recover" (-2%)
5. Panic → oversized trade to recover quickly (-3%)
6. Account now down 7% in one day, 4 losses
```

The daily loss limit stops this spiral at step 2 or 3. Without it, tilt can turn a bad day into a catastrophic one.

**Recognition:** When you feel the urge to take a trade that doesn't meet your criteria "just this once" or to "make back losses" — you're tilting. Stop immediately.

---

## Drawdown vs Strategy Failure

How do you know if a drawdown is:
a) Normal variance (stay the course), or
b) Your strategy has stopped working (need to reassess)?

```
Normal variance indicators:
- Drawdown is within historical norms for your strategy
- The trades you're losing are still within your criteria (properly set up)
- Market regime hasn't changed fundamentally
- You're executing correctly

Strategy failure indicators:
- Drawdown exceeds your worst historical drawdown by 1.5×
- Every setup that "worked before" is failing
- Market regime has clearly changed (e.g., transitioned from trending to ranging)
- You've made significant changes to your entries/exits
```

**Rule:** If drawdown exceeds 2× your historical maximum drawdown, stop trading completely. Switch to paper trading. Investigate. Don't add to losses.

---

## Recovery Protocol

When in a drawdown:

**Step 1:** Stop trading. Step back. This is not emotional — it's mechanical.
**Step 2:** Review last 20 trades in your journal. Find the pattern of losses.
**Step 3:** Identify: execution errors? Market regime change? Poor setup selection?
**Step 4:** Paper trade for 1–2 weeks to rebuild confidence and test fixes.
**Step 5:** Return with half position sizes until back above the drawdown starting point.
**Step 6:** Gradually return to full position sizes over the following month.

---

## Drawdown Tracking in Code

```python
import pandas as pd
import numpy as np

def calculate_drawdown_series(equity_curve):
    """
    equity_curve: pandas Series of portfolio values over time
    Returns: max drawdown % and drawdown series
    """
    rolling_max = equity_curve.expanding().max()
    drawdown = (equity_curve - rolling_max) / rolling_max * 100
    max_drawdown = drawdown.min()
    return max_drawdown, drawdown

def check_daily_loss_limit(trades_today, capital, limit_pct=0.02):
    """Check if daily loss limit has been hit"""
    daily_pnl = sum(t['pnl'] for t in trades_today)
    daily_loss_pct = abs(daily_pnl) / capital if daily_pnl < 0 else 0
    
    if daily_loss_pct >= limit_pct:
        print(f"⚠ DAILY LOSS LIMIT HIT: {daily_loss_pct*100:.1f}% loss today")
        print("STOP TRADING FOR TODAY.")
        return True
    else:
        print(f"Daily P&L: {daily_pnl:+.0f} ({daily_pnl/capital*100:+.1f}%) | Limit: {limit_pct*100:.0f}%")
        return False

# Simulate equity curve
np.random.seed(42)
returns = np.random.normal(0.001, 0.015, 252)  # daily returns
equity = pd.Series(100000 * np.cumprod(1 + returns))

max_dd, dd_series = calculate_drawdown_series(equity)
print(f"Maximum drawdown: {max_dd:.1f}%")
print(f"Current drawdown: {dd_series.iloc[-1]:.1f}%")
```

---

## Practical Exercise

Create a simple equity tracker spreadsheet with these columns:
```
Date | Starting Capital | Trade P&L | Ending Capital | Drawdown% | Notes
```

For each paper trading session, fill it in. After 20 sessions:
1. What is your maximum drawdown?
2. What is your average drawdown before recovery?
3. On your worst days, what happened differently? (Psychology or setup quality)

This builds your own baseline data — what is "normal" drawdown for your strategy.

---

**Previous:** [Lesson 28 — Stop-Loss Placement](28-stop-loss.md)
**Next:** [Lesson 30 — Capital Allocation](30-capital-allocation.md)
