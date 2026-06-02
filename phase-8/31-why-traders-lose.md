# Lesson 31 — Why 90% of Traders Lose

## The Data

SEBI published a study in January 2023 covering 3 years (FY2019–FY2022) of F&O traders in India:

- **89% of individual F&O traders lost money**
- Average loss: ₹1.1 lakh per trader
- Only 11% were profitable
- Of the profitable, only 1–2% had consistent returns exceeding fixed deposits
- Top 1% profitable traders made 5–10× what the bottom 89% collectively lost

This is not a crash statistic. It is the steady-state reality of retail F&O trading.

---

## Reason 1: Negative Expectancy Setups

Most retail traders take trades with R:R below 1:1. They accept small profits quickly (cut winners early) and hold large losses hoping for recovery (let losers run).

```
Typical retail pattern:
- Take ₹300 profit when available (fear of losing the profit)
- Hold ₹-600 loss hoping it recovers (refusal to accept being wrong)

Result: Win rate might be 60%, but avg win = ₹300, avg loss = ₹700
Expectancy = (0.60 × 300) - (0.40 × 700) = 180 - 280 = -₹100 per trade
Losing money despite winning 60% of the time.
```

---

## Reason 2: Trading Costs and Slippage

Most beginners underestimate total trading costs.

```
Trade: Buy 1 lot BankNifty options (15 units) at ₹200 premium
Cost of trade (one way):
  Brokerage: ₹20
  STT: 0.0625% × ₹200 × 15 = ₹1.88
  Exchange charges, SEBI fees, GST: ~₹5
  Total one way: ~₹27

Round trip (in + out): ~₹54

Your ₹200 premium needs to move to ₹203.60 just to break even.
That's 1.8% just to cover costs.
```

High-frequency traders (10+ trades/day) can lose 2–3% of capital per day just to fees, before any market losses.

---

## Reason 3: Options Theta Decay (Buyer's Curse)

Covered in Lesson 18, but worth restating as a loss reason:
- 70%+ of options bought expire worthless
- Every day of holding costs theta
- Buyers need to be right about direction AND timing AND magnitude

Most retail traders buy OTM options ("cheap" entry) with 1–3 days to expiry. These are pure lottery tickets with a ~95% probability of expiry at zero.

---

## Reason 4: Overtrading

More trades ≠ more profit. More trades = more fees, more decisions, more mistakes.

The best trading opportunities are rare. Forcing trades when the setup isn't clean = accepting negative expectancy to satisfy the need to "do something."

```
Professional trader: 2–5 quality trades per week
Overtrading retail: 10–20 trades per day
```

Professional's edge: each trade is carefully selected. Retail's problem: 80% of their trades have no edge.

---

## Reason 5: No Written Trading Plan

A trading plan is your rule set. Without it:
- You improvise each trade based on emotion/instinct
- Your "strategy" changes with market mood
- You can't identify what works vs what doesn't
- You can't backtest or improve

With a plan:
- Entry criteria are defined and consistent
- You can measure win rate, R:R, expectancy
- You can improve systematically

Most retail traders have no written plan. All top 1% traders have one.

---

## Reason 6: Recency Bias and Hot Hand Fallacy

After 3 wins: "I've figured it out! Increase size!"
After 3 losses: "This strategy doesn't work! Change it!"

Both reactions destroy accounts. Three wins in a row is statistically normal variance, not evidence of superior skill. Three losses in a row is also normal. Sample size < 30 tells you almost nothing.

---

## Reason 7: Not Accounting for Market Regime

A strategy that works in a trending market fails in a ranging market. Most traders use their strategy in all market conditions and wonder why results vary wildly.

**The solution:** Identify the current market regime (trending/ranging/high-vol) and only apply the appropriate strategy.

---

## Reason 8: Undercapitalization

Trading ₹10,000 in F&O is undercapitalized. One bad day wipes 30% of capital. Psychological pressure from small capital causes oversizing, desperation trades, and inability to hold through normal volatility.

Minimum for sustainable F&O trading: ₹2–3 lakhs in dedicated trading capital.

---

## What the 10% Do Differently

| Losing 90% | Winning 10% |
|-----------|------------|
| No written plan | Written trading plan, followed consistently |
| Random position sizes | Position sizing formula applied every trade |
| No stop-loss or moved | Hard stops, never moved against them |
| Overtrades (10–20/day) | Selective (2–5/week) |
| No journal | Detailed trade journal |
| Reactive (FOMO, panic) | Structured process |
| Buys OTM options near expiry | Understands options pricing |
| Ignores fees | Calculates break-even including all costs |
| Chases momentum | Waits for setup to come to them |
| Doesn't backtest | Tests before deploying capital |

---

## The Programmer's Advantage

As a programmer, you have structural advantages:
1. **Backtesting:** You can test strategies rigorously before risking money
2. **Journaling:** You can automate data capture and analysis
3. **Rules:** You naturally think in conditionals — trading rules are just code
4. **No ego:** Code doesn't have cognitive biases about being right
5. **Iteration:** Debug your strategy like you debug code — systematically

Use these advantages consciously.

---

**Previous:** [Lesson 30 — Capital Allocation](../phase-7/30-capital-allocation.md)
**Next:** [Lesson 32 — Trading Biases](32-trading-biases.md)
