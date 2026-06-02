# Lesson 28 — Stop-Loss Placement

## What a Stop-Loss Is

A stop-loss is a pre-defined exit that limits your loss if the trade moves against you. It is not optional. Every trade must have a stop-loss defined before entry.

**The purpose:** Remove decision-making from an emotional moment. When you're in a losing trade, your brain will find reasons to hold. The stop-loss removes the choice.

---

## Types of Stop-Losses

### 1. Technical Stop (Best Method)

Placed at the level that **invalidates your trade thesis.**

If you bought because of a bullish reversal at support:
- Stop = below the support level (if support breaks, the thesis is wrong)

```
Support at ₹490–₹500 (zone)
Bullish reversal candle forms at ₹495
Entry: ₹497

Stop: ₹488 (just below the support zone)
Reasoning: If price falls below ₹488, the support is broken → thesis is invalid → exit
```

This stop is placed at a logical level, not at a round number or arbitrary distance.

### 2. ATR-Based Stop (Volatility-Adjusted)

Stop = Entry ± N × ATR

```
ATR(14) = 200 points (BankNifty daily)
Long entry at 48,000
Stop = 48,000 - 1.5 × 200 = 47,700

This places the stop 1.5 standard moves away — outside normal noise.
```

Works well when: no clear structural level nearby, or as a sanity check on your technical stop.

### 3. Fixed Percentage Stop (Worst, But Simple)

Stop = Entry - X%

```
Entry at ₹500, fixed 2% stop = ₹490
```

Problem: The market doesn't care about percentages. Your stop may be right in the middle of a support zone (will be hit and bounce), or too wide (takes too large a loss).

Use fixed percentage only as a maximum loss cap, not as primary placement.

### 4. Time Stop

If a trade hasn't moved in your favor after N candles/days, exit.

```
Setup: You bought at support, expecting a bounce.
Time stop rule: If price hasn't bounced within 3 days, exit.
```

A setup that doesn't perform as expected is information — something changed. Capital tied up in a dead trade has opportunity cost.

---

## Stop Placement Principles

### Principle 1: Stop Must Have a Reason
"I'll stop at ₹480 because it feels right" is not a reason.
"I'll stop at ₹478 because it's below the demand zone I entered at" is a reason.

### Principle 2: Stop Must Be Outside the Noise
Nifty has a typical intraday swing (ATR) of 100–200 points. A 20-point stop will be hit by noise constantly. Stops must be wider than the expected noise.

```
Rule of thumb: stop > ATR/2 from entry
If ATR = 200, stop must be at least 100 points from entry.
```

### Principle 3: Stop-Loss Drives Position Size (Not the Other Way)

You don't choose a position size then place a stop where it's convenient. You:
1. Determine the structural stop level
2. Calculate stop distance
3. Calculate position size based on that stop + your 1–2% risk rule

If the stop distance makes the position size too small to be worth trading → skip the trade.

### Principle 4: Once Set, Don't Move Stop Against You

Moving a stop further away (giving the trade more room) is the #1 way to turn a small loss into a large loss. It is almost never justified.

**The one exception:** You may tighten your stop (move it closer to entry) as the trade proves itself — a trailing stop.

---

## Trailing Stops

A trailing stop follows price as it moves in your favor but stays put (or moves closer) when price reverses.

### Method 1: Swing Low Trailing Stop (Manual)
In an uptrend, trail your stop to just below each new higher low that forms.

```
Price: 500 → 520 → 510 (HL) → 540 → 530 (HL) → 560
Trailing stop:
  After first HL: stop at 508 (below 510)
  After second HL: stop at 528 (below 530)
  Price drops below 528: EXIT
```

### Method 2: EMA Trailing Stop
Use EMA 9 or EMA 21 as a dynamic trailing stop. Exit when price closes below EMA.

### Method 3: ATR Trailing Stop (Chandelier Exit)
```
Stop = Highest High since entry - N × ATR

Nifty long trade:
Entry: 22,000
ATR: 200 points
N: 2

Day 1 high: 22,100 → Stop = 22,100 - 400 = 21,700
Day 2 high: 22,300 → Stop = 22,300 - 400 = 21,900
Day 3 high: 22,500 → Stop = 22,500 - 400 = 22,100
Day 4: Nifty drops to 22,050 → Stop at 22,100 is hit → EXIT
```

---

## Setting Stop-Losses on Groww

### For equity delivery trades:
Groww → Portfolio → Select position → Set alert price. Note: This is only an alert, not an automatic stop. You must place a stop-loss order manually.

### For intraday trades:
When placing the order, select "SL-M" (Stop-Loss Market) order type and set your trigger price.

### For F&O:
Place a separate "SL-M" order as soon as your entry is filled. Don't wait.

**Best practice for F&O:** Use a bracket order or cover order if your broker supports it — these automatically place entry + stop in one transaction. Groww's F&O support for bracket orders is limited; check current capabilities in the app.

---

## Mental Stops vs Hard Stops

**Mental stop:** You tell yourself "I'll exit if it reaches ₹480." Not placed as an actual order.
**Hard stop:** Actual stop-loss order placed in the system.

Mental stops fail because:
- When price reaches ₹480, you think "let me just see if it bounces"
- Emotion overrides plan
- Small loss becomes large loss

**Always use hard stops for intraday and F&O trades.** Mental stops are only acceptable for positional equity where you can monitor daily.

---

## Practical Exercise

Take your last 5 hypothetical or paper trades. For each:
1. Where did you place the stop? Was it at a logical structural level?
2. What was the ATR at the time? Was your stop outside the noise (stop > ATR/2)?
3. If the stop was hit, would you have waited and it recovered? (Test your discipline — it doesn't matter. The stop was placed correctly. The outcome is separate from the decision quality.)

---

**Previous:** [Lesson 27 — Risk-Reward Ratios](27-risk-reward.md)
**Next:** [Lesson 29 — Drawdown Management](29-drawdown.md)
