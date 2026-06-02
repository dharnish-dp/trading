# Lesson 25 — Options Selling (Nifty/BankNifty Weekly)

## Why Options Selling Is the Professional's Game in India

Indian retail data (SEBI study, 2023): 89% of individual F&O traders lose money. The consistent winners are predominantly **option sellers**, not buyers.

The math:
- ~70% of all options expire worthless (OTM)
- Options sellers collect premium on every trade where options expire worthless
- Sellers have probability on their side
- But one large move can wipe weeks of gains — risk management is everything

---

## The Weekly Expiry Edge (India-Specific)

India has weekly expiries (Nifty: Thursday, BankNifty: Wednesday). This is unusual globally and creates a powerful theta-decay opportunity.

**Why weekly is preferred for selling:**
```
Monthly option (30 days): Theta decay = slow initially, fast near end
Weekly option (5 days): Theta decay = fast throughout

If you sell Monday morning and close Thursday, you capture 4-5 days of accelerated theta.
Weekly premium is not proportional to time — you often collect 40-50% of monthly premium
in just 25% of the time.
```

---

## Strategy 1: Weekly Iron Condor (Defined Risk)

Covered in Lesson 20, but here's the professional execution approach for Indian weekly expiry.

### Setup Timing
**Best entry: Monday or Tuesday morning** (gives you 3–4 days for theta to work).
Avoid entering on Thursday (same-day expiry — gamma risk too high for beginners).

### Strike Selection
```
Nifty at 22,000, Monday morning:

Sell 22,500 CE (2.5% OTM) → receive ₹45
Buy  22,700 CE (protection) → pay ₹15
Sell 21,500 PE (2.5% OTM) → receive ₹50
Buy  21,300 PE (protection) → pay ₹18

Net credit = (45-15) + (50-18) = 30 + 32 = ₹62
Per lot credit = ₹62 × 25 = ₹1,550
Max loss = (200 - 62) × 25 = ₹3,450 (if Nifty exceeds 22,700 or drops below 21,300)
```

### Exit Rules
- **Profit target:** Close when 50% of premium collected. For ₹62 credit, close at ₹31 debit.
- **Loss trigger:** If one short leg doubles in premium (₹45 CE → ₹90), exit that leg immediately.
- **Time exit:** Always close by Wednesday afternoon (don't hold to Thursday expiry — gamma risk explodes).

---

## Strategy 2: ATM Short Straddle (Aggressive, Higher Returns)

Higher risk than iron condor but generates more premium. For experienced sellers only.

### Setup
```
Nifty at 22,000:
Sell 22,000 CE at ₹150
Sell 22,000 PE at ₹145
Net credit = ₹295 × 25 = ₹7,375

Break-even: 21,705 to 22,295
If Nifty stays within this range = profit
```

**Why it's dangerous:** No wings (no protection). Unlimited theoretical loss. If Nifty gaps 2% against you, loss escalates rapidly.

**Management rules (essential):**
- Enter only when India VIX < 15 (low vol = smaller expected moves)
- Strict delta hedge: if net delta exceeds ±0.30, adjust
- Never hold ATM straddle through a major event (RBI policy, election results, budget)

---

## Strategy 3: Theta Decay Spread (Calendar Spread)

Sell near-term option, buy same strike far-term option.

```
Sell current-week 22,000 CE at ₹150
Buy next-week 22,000 CE at ₹185
Net debit = ₹35

If Nifty stays near 22,000 by current expiry:
Current CE expires at/near ₹0, next-week CE still worth ~₹130
Profit = ₹130 - ₹35 = ₹95 per lot × 25 = ₹2,375
```

**Complexity:** Requires understanding IV term structure. Best used when near-term IV > far-term IV (vol term structure is inverted — unusual situation).

---

## Managing Options Selling Positions

### The Greeks to Monitor

| Greek | What to Watch | Action |
|-------|--------------|--------|
| Delta | Net portfolio delta approaching ±0.50 | Adjust by trading underlying or opposite option |
| Theta | Always positive for seller — monitor daily P&L | Reassuring if decay is happening |
| Gamma | Spikes near expiry | Reduce size or close early near expiry |
| Vega | If IV spikes (India VIX up), positions hurt | Pre-hedge or exit if event risk |

### Adjustment Playbook

**Scenario: Nifty rallies toward your short call**

Option 1 (Roll): Buy back the short call, sell a higher strike call. Extends your profitable range.
```
Sold 22,500 CE, Nifty now at 22,300 (getting close)
Buy back 22,500 CE at ₹150 (was ₹45, loss of ₹105)
Sell 22,800 CE at ₹60
Roll cost = ₹150 - ₹60 = ₹90 debit
New short is farther away, gives more room
```

Option 2 (Stop): Just exit the losing leg if it doubles. Accept the loss. Better than a runaway loss.

Option 3 (Hedge): Buy a call spread to cap losses while leaving time for recovery. Complex, not for beginners.

**Most beginners should use Option 2 (stop).** Simple and disciplined.

---

## Risk: The Tail Risk of Selling

Every options seller's nightmare: a sudden large move (black swan).

Indian examples:
- March 2020 COVID crash: Nifty dropped 38% in 5 weeks
- Sudden RBI/SEBI policy announcements
- War/geopolitical events

**Mitigation:**
1. Always use hedges (iron condor, not naked strangle)
2. Never size up to maximum margin
3. Have a pre-defined stop-loss at the position level
4. Avoid selling before major events (check economic calendar)
5. Keep 30–40% of capital in cash as a buffer

---

## India VIX as Your Guide

| India VIX Level | Strategy |
|----------------|---------|
| < 12 | Sell wide strangles/condors (low premium but low risk) |
| 12–18 | Ideal for iron condors — good premium, manageable risk |
| 18–25 | Sell condors/strangles with caution, use strict stops |
| > 25 | Reduce size significantly. Consider switching to buying puts. |

---

## Margin and Capital Required

On Groww for Nifty Iron Condor:
- SPAN + Exposure margin ≈ ₹80,000–₹1,20,000 per lot (check Groww's margin calculator before every trade — varies with volatility)
- For 2 lots safely: ₹2,50,000 capital recommended (leaves buffer)
- Never use full capital as margin — you need buffer for adjustments

---

## Practical Exercise

Using **Sensibull paper trading** (sensibull.com — free):

1. On the next Monday morning, set up a Nifty Iron Condor:
   - Strike selection: 2% OTM on each side
   - Note premium collected, break-even levels
2. Track it for 3 days
3. Did you need to adjust? Was one leg threatened?
4. Close by Wednesday. What was the result?

Do this 5 times in paper trading before using real money.

---

**Previous:** [Lesson 24 — Mean Reversion](24-mean-reversion.md)
**Next:** [Lesson 26 — Position Sizing](../phase-7/26-position-sizing.md)
