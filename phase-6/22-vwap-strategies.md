# Lesson 22 — VWAP Intraday Strategies

## Why a Full Lesson on VWAP Strategies

VWAP was introduced in Lesson 16 as an indicator. This lesson is about building complete trading strategies around it — specific entry rules, stop placement, and target logic tested in Indian markets.

---

## Strategy 1: VWAP Pullback (Trend Continuation)

The cleanest VWAP strategy. Works best on trend days.

### Setup Conditions
1. Market opens with a clear gap (up or down) and continues in gap direction
2. Price is above VWAP (for longs) or below VWAP (for shorts)
3. VWAP is sloping in the direction of the trade

### Entry Rules
```
Bull setup:
  - Price > VWAP
  - VWAP sloping up
  - Price pulls back and touches or approaches VWAP
  - A reversal candle forms at VWAP (hammer, bullish engulfing)
  → Buy on close of reversal candle
  → Stop: below the candle's low (must be close to VWAP)
  → Target 1: Intraday high (prior swing high)
  → Target 2: VWAP + 1σ or + 2σ band

Bear setup (mirror image):
  - Price < VWAP, VWAP sloping down
  - Price rallies to touch VWAP
  - Rejection candle at VWAP
  → Sell short at rejection
```

### Time Filter
Best entries: 09:45–11:30 and 14:00–15:00.
Avoid: 11:30–14:00 (dead zone) and 15:00–15:30 (close rush).

---

## Strategy 2: VWAP Reclaim

Stronger signal than pullback. Best for explosive moves.

### Setup
1. Market opens below VWAP (bearish start) or drops below VWAP
2. At some point, price surges back above VWAP with strong volume
3. Price then pulls back to test VWAP from above
4. VWAP holds as support on the retest

### Entry
```
Step 1: Wait for price to close above VWAP (the reclaim)
Step 2: Wait for the retest (price returns toward VWAP but stays above it)
Step 3: Enter long on the retest — a hammer or small green candle near VWAP
Step 4: Stop just below VWAP (if broken, reclaim was false)
Step 5: Target = prior high of the day or PDH
```

**Why this works:** When bears controlled the day and then lose VWAP, they become buyers (covering shorts) + new bulls pile in. The retest filters out the weak longs who chased the initial reclaim.

---

## Strategy 3: VWAP Band Fade (Mean Reversion)

Works on sideways/choppy days. Fades extreme moves back to VWAP.

### Setup
- Price stretches to VWAP +2σ or −2σ band
- At the band, a reversal candle forms
- Fade the move back toward VWAP

```
Bull fade:
  - Price drops to VWAP -2σ
  - Hammer / bullish engulfing forms
  - Enter long, target VWAP, stop below the candle's low

Bear fade:
  - Price rises to VWAP +2σ
  - Shooting star / bearish engulfing
  - Short, target VWAP, stop above the candle's high
```

**Warning:** Do NOT use band fades on strong trend days. If it's a trend day, price will walk the band. Use this only when price is oscillating without clear direction.

**Trend day filter:** If price has already broken the ORH or ORL convincingly → trend day → use VWAP pullback, not band fade.

---

## Distinguishing Trend Day vs Range Day

This decision determines which VWAP strategy to use.

| Indicator | Trend Day | Range Day |
|-----------|-----------|-----------|
| Gap direction | Large gap (>0.5%) | Flat/small gap |
| First 30-min candle | Large directional bar | Inside bar or oscillating |
| VWAP slope | Steep | Flat |
| Price vs VWAP | Staying far away | Oscillating above/below |
| OI (BankNifty) | Large OI buildup in one direction | Both sides building |

**Rule:** If you can't tell by 10:00, assume range day (safer). It's better to miss a trend day than trade a range day with trend strategies.

---

## VWAP + ORB Combination

Best-in-class setup: ORB breakout confirmed by VWAP.

```
9:45: ORB high breakout occurs
Check: Is price above VWAP? Is VWAP sloping up?
If yes: Double confirmation → enter long with ORB rules
If VWAP is below the breakout but flat/sloping down: Wait or skip
```

When ORB and VWAP both agree → highest confidence intraday trade.

---

## VWAP for Options Entry Timing

You have a directional options trade planned for the day. VWAP tells you when to enter:

```
You're bullish on Nifty today (daily chart says so).
You want to buy Nifty calls.

Don't buy at 9:15 (price discovery chaos).
Wait for:
  1. Price establishes above VWAP
  2. First pullback to VWAP
  3. VWAP holds → reversal candle
  → Now buy ATM calls

Better entry = better premium = more profit potential.
```

---

## Practical Exercise

Open TradingView → BankNifty 5-min chart → Add VWAP + VWAP ± 2σ.

For the last 5 trading sessions, classify each day as trend day or range day. Then:
1. On trend days: find VWAP pullback entries. Did they work?
2. On range days: find VWAP band fade entries. Did they work?
3. Find 1 VWAP reclaim. What happened after the retest?

Log everything. The goal is pattern recognition through repetition.

---

## Programmer Angle

```python
def classify_market_day(df_5min):
    """
    Classify intraday market as trend or range day.
    df_5min: 5-min OHLCV for one trading day
    """
    if len(df_5min) < 10:
        return "insufficient_data"
    
    # Calculate VWAP
    tp = (df_5min['High'] + df_5min['Low'] + df_5min['Close']) / 3
    vwap = (tp * df_5min['Volume']).cumsum() / df_5min['Volume'].cumsum()
    
    # Classify: how much time above vs below VWAP?
    price = df_5min['Close']
    above_vwap = (price > vwap).sum()
    below_vwap = (price < vwap).sum()
    total = len(df_5min)
    
    pct_above = above_vwap / total
    
    # Opening range
    or_high = df_5min['High'].iloc[:6].max()  # 30-min
    or_low = df_5min['Low'].iloc[:6].min()
    last_price = price.iloc[-1]
    
    # Gap
    day_open = df_5min['Open'].iloc[0]
    
    if pct_above > 0.75:  # Mostly above VWAP all day = bull trend
        return "bull_trend_day"
    elif pct_above < 0.25:  # Mostly below VWAP = bear trend day
        return "bear_trend_day"
    elif last_price > or_high:  # ORB up
        return "bull_trend_day"
    elif last_price < or_low:  # ORB down
        return "bear_trend_day"
    else:
        return "range_day"
```

---

**Previous:** [Lesson 21 — ORB Strategy](21-orb-strategy.md)
**Next:** [Lesson 23 — Trend Following Setups](23-trend-following.md)
