# Lesson 30 — Capital Allocation Rules

## The Capital Buckets Framework

Never put all your capital into active trading. Structure it in buckets.

```
Total Available Capital: ₹5,00,000

Bucket 1 — Emergency Fund (never trade this): 6 months expenses elsewhere
Bucket 2 — Long-term investments (not trading): 40% → ₹2,00,000 (index funds, etc.)
Bucket 3 — Active trading capital: 60% → ₹3,00,000
  └── Trading buffer (undeployed): 30% of trading capital → ₹90,000
  └── Actually deployable: 70% → ₹2,10,000
```

**Why keep buffer:** Margin calls, drawdown recovery, new opportunities. Traders who deploy 100% of capital eventually face a forced exit at the worst time.

---

## Within Your Trading Capital

Allocate across different strategies and timeframes:

```
Trading capital: ₹3,00,000

Intraday (F&O): 30% = ₹90,000  (higher turnover, defined daily risk)
Swing trades (equity): 40% = ₹1,20,000 (longer hold, less monitoring)
Options strategies: 30% = ₹90,000  (iron condors, selling premium)
Buffer: ₹0 from these buckets (already allocated above)
```

This prevents one bad trade from disrupting your entire book.

---

## Per-Trade Allocation Rules

**Rule 1: Never exceed 20% of trading capital in a single position**

Even if your position sizing formula says 50 shares at ₹2,000 = ₹1,00,000 (33% of ₹3L capital), cap it. Concentration risk is real.

**Rule 2: Never exceed 5% of trading capital in options premium at any one time**

Options go to zero. ₹15,000 in options premium max if you have ₹3L trading capital.

**Rule 3: Keep 30% undeployed at all times**

When great opportunities arise (post-crash setups, unusual situations), you need capital. Always have dry powder.

---

## Groww-Specific Capital Planning

### Intraday on Groww
Groww provides 5× intraday leverage on most stocks (check specific stock leverage in the Groww app).
This means ₹20,000 can control ₹1,00,000 in positions.

**Caution:** Leverage amplifies both gains and losses. 5× leverage means a 1% adverse move = 5% of your margin capital lost. Use leverage deliberately, not by default.

### F&O Margin on Groww
SEBI mandates SPAN + Exposure margins. Groww shows required margin before order placement. Use Groww's margin calculator in the F&O section.

### Pledging Shares (Margin Against Holdings)
You can pledge your equity holdings on Groww to get margin for F&O trading.
- Groww shows pledging option in Portfolio → Holdings
- Haircut applies (you get 70–80% of holdings value as margin)
- Risk: If F&O trades go against you, your shares could be sold to cover losses

**Recommendation:** Don't pledge shares until you're profitable consistently. This feature creates over-leverage temptation.

---

## Scaling Up Capital Over Time

Start small. Prove your strategy before deploying more capital.

```
Month 1–3:   ₹50,000 trading capital (learning, paper trading + tiny live trades)
Month 4–6:   ₹1,00,000 (if profitable in paper, small live trades)
Month 7–12:  ₹2,00,000 (if 6 months positive in live trading)
Year 2+:     Scale based on proven monthly returns
```

The biggest mistake: deploying large capital before you have a proven edge. Losing ₹5L is not just a financial loss — it also ends your trading career emotionally.

---

## Position Sizing Matrix (Quick Reference)

| Capital | Risk/Trade (1%) | Max per Trade (20%) | Option Premium Max (5%) |
|---------|----------------|--------------------|-----------------------|
| ₹50,000 | ₹500 | ₹10,000 | ₹2,500 |
| ₹1,00,000 | ₹1,000 | ₹20,000 | ₹5,000 |
| ₹3,00,000 | ₹3,000 | ₹60,000 | ₹15,000 |
| ₹5,00,000 | ₹5,000 | ₹1,00,000 | ₹25,000 |
| ₹10,00,000 | ₹10,000 | ₹2,00,000 | ₹50,000 |

---

## Monthly Capital Review Process

At the end of each month:
1. Check total trading P&L
2. If profitable for 3 consecutive months → consider increasing capital by 20%
3. If in drawdown → maintain or reduce capital until 2 consecutive profitable months
4. Never add capital to a losing strategy trying to "trade out of a hole"

---

## Common Mistakes

1. **Starting with too much capital** — deploying ₹5L on day one before you've proven your strategy. Losses at this scale are psychologically devastating and end careers.
2. **Zero buffer** — deploying 100% of capital. When a margin call hits or a great opportunity appears, you have nothing left. Always keep 30% undeployed.
3. **No bucket separation** — mixing emergency fund with trading capital. A bad month shouldn't threaten your rent.
4. **Increasing allocation after wins** — "I'm on a roll, let me add more." Streaks are variance, not skill. Add capital only on rolling 30-trade data, not recent momentum.
5. **Pledging shares before profitability** — Groww's pledging feature creates a dangerous loop: F&O loss → forced sell of pledged shares → realised equity loss. Only pledge once you have consistent profitable history.
6. **Not accounting for taxes in capital math** — F&O income is taxed at your slab rate. If you're in the 30% slab, a 10% gross annual return is ~7% net. Plan around net return.

---

## Practical Exercise

Build your personal capital allocation sheet. Open Google Sheets and create:

```
Sheet 1: Capital Buckets
  Total savings: ₹[X]
  Emergency fund (6 months expenses, elsewhere): ₹[Y]
  Long-term investments (index funds etc.): ₹[Z]
  Active trading capital: ₹[remaining]
  ├── Buffer (30%, undeployed): ₹
  └── Deployable: ₹
      ├── Intraday F&O (30%): ₹
      ├── Swing equity (40%): ₹
      └── Options strategies (30%): ₹

Sheet 2: Per-Trade Limits
  1% risk amount: ₹
  Max position size (20%): ₹
  Max options premium (5%): ₹
```

Fill in your actual numbers. Review this sheet at the start of every month. Capital allocation decisions made with a clear head before market opens — never during trading.

---

## Programmer Angle

```python
class CapitalAllocator:
    """Track and enforce capital allocation rules"""
    
    def __init__(self, total_trading_capital):
        self.total = total_trading_capital
        self.buffer_pct = 0.30        # 30% always undeployed
        self.max_single_pct = 0.20    # max 20% in one position
        self.max_options_pct = 0.05   # max 5% in option premium
        self.risk_per_trade_pct = 0.01  # 1% risk per trade
        
        self.deployable = self.total * (1 - self.buffer_pct)
        self.open_positions = {}      # symbol → current exposure
    
    def can_open_position(self, symbol, exposure):
        current_total = sum(self.open_positions.values())
        
        if exposure > self.total * self.max_single_pct:
            return False, f"Exceeds 20% max position: ₹{self.total * self.max_single_pct:.0f}"
        
        if current_total + exposure > self.deployable:
            return False, f"Exceeds deployable capital: ₹{self.deployable:.0f}"
        
        return True, "OK"
    
    def position_size_for_trade(self, entry, stop):
        risk_amount = self.total * self.risk_per_trade_pct
        risk_per_unit = entry - stop  # assumes long trade
        units = int(risk_amount / risk_per_unit)
        exposure = units * entry
        return units, exposure, risk_amount
    
    def summary(self):
        deployed = sum(self.open_positions.values())
        print(f"Total capital:    ₹{self.total:,.0f}")
        print(f"Buffer (30%):     ₹{self.total * 0.30:,.0f}")
        print(f"Deployable:       ₹{self.deployable:,.0f}")
        print(f"Currently deployed: ₹{deployed:,.0f} ({deployed/self.total*100:.1f}%)")
        print(f"Available:        ₹{self.deployable - deployed:,.0f}")
        print(f"Risk per trade:   ₹{self.total * self.risk_per_trade_pct:,.0f}")

# Example
allocator = CapitalAllocator(300000)  # ₹3,00,000
units, exposure, risk = allocator.position_size_for_trade(entry=500, stop=480)
ok, msg = allocator.can_open_position("HDFCBANK", exposure)
print(f"Trade: {units} shares @ ₹500, exposure ₹{exposure:,.0f}, risk ₹{risk:,.0f}")
print(f"Allowed: {ok} — {msg}")
allocator.summary()
```

---

**Previous:** [Lesson 29 — Drawdown Management](29-drawdown.md)
**Next:** [Lesson 31 — Why 90% Traders Lose](../phase-8/31-why-traders-lose.md)
