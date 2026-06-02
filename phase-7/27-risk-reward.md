# Lesson 27 — Risk-Reward Ratios

## What R:R Means

Risk-Reward Ratio (R:R) = Potential profit / Potential loss for a trade.

```
Entry: ₹500
Stop:  ₹480  → Risk = ₹20
Target: ₹540 → Reward = ₹40
R:R = 40/20 = 1:2
```

A 1:2 R:R means for every ₹1 you risk, you aim to make ₹2.

---

## Why R:R Determines Profitability

**The math of expectancy:**

```
Expectancy = (Win rate × Avg win) - (Loss rate × Avg loss)

For a strategy to be profitable: Expectancy > 0

Example 1: 40% win rate, 1:2 R:R
Expectancy = (0.40 × 2) - (0.60 × 1) = 0.80 - 0.60 = +0.20
Profitable! Even with only 40% wins.

Example 2: 60% win rate, 1:1 R:R
Expectancy = (0.60 × 1) - (0.40 × 1) = +0.20
Same expectancy!

Example 3: 70% win rate, 0.5:1 R:R (win ₹0.50 for every ₹1 risked)
Expectancy = (0.70 × 0.5) - (0.30 × 1) = 0.35 - 0.30 = +0.05
Barely positive. High win rate ≠ profitable without good R:R.
```

**The insight:** A low win rate (40–50%) with good R:R (1:2 or better) is more sustainable than a high win rate with poor R:R.

---

## Minimum Viable R:R by Strategy

| Strategy | Minimum R:R | Why |
|----------|------------|-----|
| Scalping | 1:1.5 | High frequency compensates for narrow margins |
| Intraday | 1:2 | Standard |
| Swing trades | 1:2.5 | Fewer trades, need each to count |
| Options buying | 1:3 | Low probability, need big wins to compensate |
| Trend trades | 1:3+ | Rare but large wins define trend traders |

**Never take a trade with R:R below 1:1.5.** Below this, the math doesn't work unless your win rate is extremely high (which isn't reliably achievable).

---

## How to Calculate R:R Before Every Trade

**Step 1:** Identify entry price.
**Step 2:** Identify stop-loss level (based on structure, not arbitrary).
**Step 3:** Identify target (based on next key level, measured move, or ATR-based).
**Step 4:** Calculate: R:R = (Target - Entry) / (Entry - Stop).
**Step 5:** If R:R < 1:2, skip the trade or adjust stop/target.

```python
def check_rr(entry, stop, target, min_rr=2.0):
    risk = entry - stop  # for long trade
    reward = target - entry
    rr = reward / risk
    print(f"Risk: ₹{risk:.2f} | Reward: ₹{reward:.2f} | R:R: 1:{rr:.2f}")
    if rr >= min_rr:
        print("✓ Trade viable")
    else:
        print(f"✗ R:R too low. Need target of ₹{entry + risk * min_rr:.2f}+ for 1:{min_rr}")
    return rr

check_rr(entry=22100, stop=22000, target=22300)
# Risk: 100 | Reward: 200 | R:R: 1:2.0 ✓
```

---

## Adjusting Your Target (Not Your Stop)

**Never widen your stop to improve R:R.** Your stop is placed at the technical level that invalidates your trade idea. Moving it wider just means taking a bigger loss when wrong.

Instead, if R:R is poor, ask:
- Is there a further target level I'm not seeing?
- Is this the right entry point, or should I wait for a better entry?
- Is this trade even worth taking?

**"If the trade isn't good enough, don't take it."** No trade is also a valid decision.

---

## R:R in Options

Options add leverage but alter the R:R calculation.

**Buying options:**
Your max risk = premium paid. Your reward = premium increase.

```
Buy Nifty 22,200 Call at ₹80
If Nifty goes to 22,400: Call worth ~₹200
R:R = (200-80)/80 = 1.5× (150% return on premium)

But what's the probability? Delta was ~0.30 → 30% chance ITM.
Adjusted R:R = 0.30 × 150% - 0.70 × 100% = 45% - 70% = -25%
Negative expectancy unless your entry timing is better than random!
```

This math explains why most options buyers lose. The premium already prices in the probability.

**Your edge in options buying:** Better-than-random timing. If your technical analysis gives you 55% accuracy (instead of 30%), the math flips positive.

---

## Consecutive Loss Management

Even with good R:R, losing streaks happen. At 40% win rate, runs of 5–6 consecutive losses occur regularly.

```python
# Probability of N consecutive losses at given win rate
def prob_n_losses(win_rate, n):
    return (1 - win_rate) ** n

print(f"5 losses in a row (40% wins): {prob_n_losses(0.40, 5)*100:.1f}%")
# ~7.8% — happens roughly 1 in 13 sequences of 5 trades
```

This is normal. The rule: **Don't change your strategy during a losing streak.** The edge only appears over large sample sizes (50+ trades). Changing your approach after 5 losses destroys consistency.

---

## Common Mistakes

1. **Setting targets at round numbers** — "I'll target ₹22,500 because it's round" when the actual next resistance is ₹22,380. Round numbers are not targets; key levels are.
2. **Calculating R:R after entry** — R:R must be calculated before entry. After you're in, you're biased. The calculation before entry is objective.
3. **Widening the stop to achieve better R:R** — this is backwards. A wider stop means a larger loss when wrong. R:R must be earned through better entry price, not manufactured through looser stops.
4. **Ignoring slippage and brokerage** — your real R:R is slightly worse than calculated because of transaction costs. At ₹20 brokerage per side + charges, small R:R setups become negative expectancy.
5. **Comparing R:R across different instruments without normalizing** — a 1:2 R:R on a ₹100 stop vs a 1:2 on a ₹1,000 stop are completely different in rupee terms. Always think in R-multiples AND rupees.
6. **Forcing trades to meet minimum R:R by choosing arbitrary targets** — if you can't find a logical target that gives 1:2, the setup doesn't qualify. Don't invent targets.

---

## Practical Exercise

Review your last 20 hypothetical or paper trades:

1. Calculate R:R for each trade at the time of entry
2. What was the average R:R?
3. What was your actual win rate?
4. Calculate expectancy: (win_rate × avg_rr) - (loss_rate × 1)
5. Is your strategy expectancy positive?

If negative → problem is either R:R too low or win rate too low. Fix R:R first (easier to control than win rate).

---

**Previous:** [Lesson 26 — Position Sizing](26-position-sizing.md)
**Next:** [Lesson 28 — Stop-Loss Placement](28-stop-loss.md)
