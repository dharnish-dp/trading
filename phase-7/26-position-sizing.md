# Lesson 26 — Position Sizing

## Why Position Sizing Determines Survival

Two traders use the same strategy with 50% win rate and 1:2 R:R. Trader A risks 20% per trade. Trader B risks 2% per trade.

```python
import numpy as np

def simulate_equity(starting_capital, risk_pct, win_rate, rr, n_trades=100, simulations=1000):
    results = []
    for _ in range(simulations):
        capital = starting_capital
        for _ in range(n_trades):
            if np.random.random() < win_rate:
                capital *= (1 + risk_pct * rr)
            else:
                capital *= (1 - risk_pct)
        results.append(capital)
    return np.mean(results), np.percentile(results, 5)  # avg, worst 5%

avg_20, worst_20 = simulate_equity(100000, 0.20, 0.50, 2.0)  # 20% risk
avg_2, worst_2   = simulate_equity(100000, 0.02, 0.50, 2.0)  # 2% risk

print(f"20% risk: avg={avg_20:.0f}, worst 5%={worst_20:.0f}")
print(f"2% risk:  avg={avg_2:.0f}, worst 5%={worst_2:.0f}")
# 20% risk often leads to ruin. 2% risk compounds reliably.
```

**Position sizing is the difference between ruin and success regardless of strategy.**

---

## The Fixed Percentage Risk Model

**Rule: Risk no more than 1–2% of total capital on any single trade.**

This is not the amount you invest. This is the amount you are prepared to LOSE.

```
Capital = ₹1,00,000
Risk per trade = 1% = ₹1,000

Trade example:
Stock at ₹500
Stop-loss at ₹480 → risk per share = ₹20

Shares to buy = Risk amount / Risk per share
              = ₹1,000 / ₹20
              = 50 shares

Position value = 50 × ₹500 = ₹25,000 (25% of capital deployed)
Maximum loss   = 50 × ₹20 = ₹1,000 (1% of capital) ✓
```

**This is the formula. Memorize it:**
```
Shares/Lots = (Capital × Risk%) / (Entry Price - Stop Price)
```

---

## Position Sizing for Different Instruments

### For Stocks
```python
def calculate_stock_position(capital, risk_pct, entry, stop):
    risk_amount = capital * risk_pct
    risk_per_share = entry - stop  # for long trade
    shares = int(risk_amount / risk_per_share)
    position_value = shares * entry
    return {
        'shares': shares,
        'position_value': position_value,
        'risk_amount': shares * risk_per_share,
        'capital_deployed_pct': position_value / capital * 100
    }

result = calculate_stock_position(
    capital=100000,
    risk_pct=0.01,  # 1%
    entry=500,
    stop=480
)
print(result)
# {'shares': 50, 'position_value': 25000, 'risk_amount': 1000, 'capital_deployed_pct': 25.0}
```

### For Futures (F&O)
Position size is in lots. Each lot has a lot size and a point value.

```python
def calculate_futures_position(capital, risk_pct, entry, stop, lot_size, point_value=1):
    risk_amount = capital * risk_pct
    risk_per_lot = abs(entry - stop) * lot_size * point_value
    lots = int(risk_amount / risk_per_lot)
    return max(1, lots)  # minimum 1 lot

# Nifty futures: entry=22000, stop=21900, lot_size=25
lots = calculate_futures_position(
    capital=500000, risk_pct=0.01,
    entry=22000, stop=21900, lot_size=25
)
# Risk = 100 points × 25 = ₹2,500 per lot
# Max loss = ₹5,000 (1% of 5L) → 2 lots
print(f"Lots to trade: {lots}")
```

### For Options (Buyers)
Simpler: your max loss = premium paid. Ensure premium × lot size ≤ risk amount.

```python
def calculate_option_lots(capital, risk_pct, premium, lot_size):
    risk_amount = capital * risk_pct
    cost_per_lot = premium * lot_size
    lots = int(risk_amount / cost_per_lot)
    return max(1, lots)

# Capital=1L, risk 2%, Nifty CE at ₹100, lot=25
lots = calculate_option_lots(100000, 0.02, 100, 25)
# risk_amount = ₹2,000, cost_per_lot = ₹2,500 → 0 → round up to 1
print(f"Option lots: {lots}")
```

---

## The Kelly Criterion (Advanced Position Sizing)

The Kelly formula gives the theoretically optimal fraction of capital to risk.

```
Kelly % = (Win rate × RR - Loss rate) / RR

Where:
RR = Average win / Average loss
Loss rate = 1 - Win rate

Example:
Win rate = 55%, RR = 1.5
Kelly = (0.55 × 1.5 - 0.45) / 1.5
      = (0.825 - 0.45) / 1.5
      = 0.375 / 1.5
      = 0.25 (25%)
```

Kelly says risk 25% per trade. **This is too aggressive.** Professional traders use "Half Kelly" or "Quarter Kelly."

Half Kelly = 12.5% → Still high.
Quarter Kelly = 6.25% → More practical but still above most trader's comfort.

**Practical use:** Kelly as ceiling. Don't exceed it. Start at 1–2% and only scale up with proven positive expectancy.

---

## Correlation and Portfolio Risk

If you have 5 open trades all in Nifty-related instruments, they are correlated. A Nifty crash hits all 5 simultaneously.

```
5 trades × 2% risk each = 10% theoretical max loss
But if all correlated: effective risk = 10% in one move

Diversification rule:
- Max 2–3 open correlated trades at same time
- Different sectors, different instruments = lower correlation
- Cash reserve: 30–40% always undeployed (for opportunities and cushion)
```

---

## Scaling In and Out

**Scaling in:** Add to a winning position as it proves you right.
- Initial entry at 50% of max position size
- Add second lot when price confirms direction (first target hit)
- Never add to a losing trade

**Scaling out:** Take partial profits at intermediate targets.
- Sell 50% at Target 1 (1:1 R:R)
- Let remaining 50% run to Target 2 (1:2 R:R)
- Move stop to breakeven after taking partial profits
- Downside: you miss some upside. Upside: you bank profits and remove stress.

---

## Common Mistakes

1. **Using a fixed lot size regardless of stop-loss distance** — a tight stop requires more lots than a wide stop for the same rupee risk. Always calculate.
2. **Overriding the position size "just this once"** — slippery slope to ruin
3. **Not accounting for brokerage** — at 1% risk per trade with high frequency, brokerage eats returns
4. **Ignoring correlation** — 5 "different" positions that all dump together

---

## Practical Exercise

Open a spreadsheet. Create columns:
```
Trade | Capital | Risk% | Risk₹ | Entry | Stop | Shares/Lots | Position₹ | Capital%
```

Fill in 10 hypothetical trades using different entries and stops. Practice calculating position size for each without thinking. This needs to become automatic.

---

**Previous:** [Lesson 25 — Options Selling](../phase-6/25-options-selling.md)
**Next:** [Lesson 27 — Risk-Reward Ratios](27-risk-reward.md)
