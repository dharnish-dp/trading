# Lesson 02 — Candlesticks Deep Dive

## Why This Lesson Exists Even Though You Know Candlesticks
Most traders know candlestick names. Almost none understand what they actually represent. A candlestick is not a signal — it is a **compressed record of a battle between buyers and sellers** over a time period. Once you see it this way, you read charts entirely differently.

---

## Anatomy of a Candlestick

```
      │  ← Upper wick (shadow): highest price reached in this period
   ┌──┴──┐
   │     │  ← Body: range between Open and Close
   │     │
   └──┬──┘
      │  ← Lower wick: lowest price reached in this period

Green/White candle: Close > Open (buyers won)
Red/Black candle:   Close < Open (sellers won)
```

### What Each Part Tells You

| Part | What Actually Happened |
|------|----------------------|
| Long body | Strong conviction — one side dominated the entire period |
| Small body | Indecision — buyers and sellers roughly equal |
| Long upper wick | Buyers pushed price up but sellers rejected it hard |
| Long lower wick | Sellers pushed price down but buyers rejected it hard |
| No wick (shaved candle) | Complete dominance — price moved in one direction, no fight |

---

## The Four Data Points

Every candle = Open, High, Low, Close (OHLC).

- **Open:** First trade price of the period
- **High:** Highest trade executed in the period
- **Low:** Lowest trade executed in the period
- **Close:** Last trade price of the period (most important — reflects final sentiment)

On a 5-minute chart: each candle = 5 minutes of trading. Open = 09:15:00 first trade. Close = 09:19:59 last trade.

---

## Reading Context, Not Just Patterns

**The single most important rule:**
> A candlestick pattern means nothing without context. The same pattern at support is bullish. The same pattern in the middle of nowhere is noise.

### Context Checklist for Every Pattern
1. Where is it on the chart? (At support? At resistance? In the middle?)
2. What is the trend before it? (Uptrend? Downtrend? Sideways?)
3. What is the volume on this candle vs average? (High volume = more meaningful)
4. What timeframe are you on? (Daily patterns > 5-minute patterns in significance)

---

## Core Candlestick Patterns — The Real Meaning

### Doji
```
      │
   ───┼───  (open ≈ close, body is tiny)
      │
```
**What happened:** Buyers and sellers fought all period and ended exactly where they started. Neither won.
**Meaning:** Indecision. By itself = nothing. At top of uptrend with high volume = potential reversal. At bottom of downtrend = potential reversal.
**Common mistake:** Trading every doji. Most dojis are noise in the middle of a range.

---

### Hammer / Hanging Man
```
   ┌───┐    (small body at top)
   └───┘
      │
      │      (long lower wick, 2x body minimum)
      │
```
**Hammer** = appears at the bottom of a downtrend. Sellers pushed price down hard, buyers rejected it and closed near open. Buyers showed up.

**Hanging Man** = same shape but appears at top of uptrend. Sellers tried to take price down — warning that selling pressure is building.

**Confirmation rule:** Never trade hammer/hanging man without the next candle confirming. Hammer is only valid if next candle closes above hammer's body.

---

### Inverted Hammer / Shooting Star
```
      │
      │      (long upper wick)
   ┌───┐
   └───┘     (small body at bottom)
```
**Inverted Hammer** = at bottom of downtrend. Buyers pushed up hard, sellers knocked it back, but buyers still showed willingness. Bullish if confirmed.

**Shooting Star** = at top of uptrend. Buyers pushed up, sellers rejected completely. Bearish. Same shape, different context.

---

### Engulfing Patterns
```
Bullish Engulfing:        Bearish Engulfing:
   ┌─┐                        ┌────┐
   └─┘  ← small red           └────┘  ← large red engulfs
  ┌───┐ ← large green engulfs  ┌──┐
  └───┘   the red body         └──┘  ← small green
```

**Bullish Engulfing:** After a downtrend, a large green candle completely engulfs the previous red candle's body. Buyers overwhelmed sellers decisively.

**Bearish Engulfing:** After an uptrend, a large red candle engulfs the previous green. Sellers overwhelmed buyers.

**Strength increases when:**
- The engulfing candle has significantly higher volume
- It appears at a key support/resistance level
- The engulfed candle is small (easier to engulf = weaker signal)

---

### Marubozu
```
  ┌───┐
  │   │  ← No wicks at all
  └───┘
```
**Green Marubozu:** Open = Low, Close = High. Buyers dominated 100%. Strong bullish.
**Red Marubozu:** Open = High, Close = Low. Sellers dominated 100%. Strong bearish.

These are the strongest single-candle signals because there was no fight — one side completely controlled the period.

---

### Spinning Top
```
      │
   ┌──┴──┐  ← small body
   └──┬──┘
      │
```
Small body with roughly equal wicks on both sides. Maximum indecision. Meaningful only at extremes (top/bottom of trend).

---

### Harami (Inside Bar)
```
┌─────┐
│     │  ← large candle (mother bar)
│  ┌─┐│
│  └─┘│  ← small candle inside mother's body
└─────┘
```
Second candle is completely inside first candle's body. Shows momentum is contracting. Setup for a potential breakout. Direction of breakout = direction of next significant move.

---

### Morning Star / Evening Star (3-candle)
```
Morning Star (bullish reversal at bottom):
   ─┐        small candle     ┌─
    │  →    (doji/spinner)  → │  (large green)
   ─┘                         └─
  (large red)

Evening Star (bearish reversal at top):
   ┌─        small candle      ─┐
   │  →    (doji/spinner)  →    │
   └─                           ─┘
  (large green)              (large red)
```

**Pattern requires:**
1. Strong trend candle (red for morning, green for evening)
2. Gap + small body or doji (indecision)
3. Strong reversal candle closing into the first candle's body by at least 50%

---

### Three White Soldiers / Three Black Crows
```
Three White Soldiers:    Three Black Crows:
  ┌─┐                      ─┐
  └─┘ ┌─┐                   └─┐
      └─┘ ┌─┐                  └─┐
          └─┘                    └─
```
Three consecutive strong candles in the same direction, each opening within previous body, closing near high/low.
**Strong continuation signal.** Most reliable after a period of consolidation.

---

## Volume + Candlestick = Real Signal

```python
# How to think about it (programmer framing):
signal_strength = candle_pattern * volume_ratio

# volume_ratio = current_volume / average_20_period_volume
# If volume_ratio > 1.5 and pattern exists → strong signal
# If volume_ratio < 0.8 and pattern exists → weak/ignore signal
```

A reversal candle on 3x average volume is far more significant than the same candle on 0.5x volume. Volume = conviction.

---

## Candlestick Timeframe Hierarchy

| Timeframe | Significance | Use For |
|-----------|-------------|---------|
| Monthly | Highest | Long-term support/resistance |
| Weekly | Very high | Trend direction, major S/R |
| Daily | High | Swing trade setups |
| 1 hour | Medium | Intraday bias |
| 15 min | Medium-low | Entry timing |
| 5 min | Low | Scalping entry precision |
| 1 min | Noise mostly | Scalping only |

A doji on a daily chart is infinitely more significant than a doji on a 1-minute chart.

---

## Gaps (India-specific)

**Gap Up:** Today's open > yesterday's close. Overnight buyers outnumbered sellers.
**Gap Down:** Today's open < yesterday's close.

In Indian markets, gaps happen:
- After results (quarterly earnings)
- After global events (US Fed, elections)
- After SGX Nifty signal (pre-market indicator from Singapore)

**Gap Fill:** Markets often "fill the gap" — price returns to the pre-gap level. Not always, not immediately, but statistically common (60–70% of gaps fill within days/weeks).

---

## Common Mistakes

1. **Pattern hunting without context** — seeing a hammer at random = noise
2. **Trading patterns on low timeframes** — 1-min and 5-min patterns have too much noise
3. **Not waiting for candle close** — patterns only valid on closed candles, not forming ones
4. **Ignoring volume** — same pattern, completely different meaning with/without volume
5. **Over-relying on candlesticks alone** — candlesticks are one input, not a complete strategy

---

## Practical Exercise

Open TradingView (free account). Load chart for **BANKNIFTY** or **NIFTY**. Set to Daily timeframe.

1. Find 5 hammers or inverted hammers. For each: Was it at support? What did the next candle do?
2. Find 3 engulfing patterns. What was the trend before? What happened after?
3. Find a gap up or gap down. Did the gap fill within 5 days?

Write down your observations. You are pattern-recognizing with context, not just naming candles.

---

## Programmer Angle

```python
import yfinance as yf
import pandas as pd

# Download Nifty data
nifty = yf.download("^NSEI", period="1y", interval="1d")

# Identify bullish engulfing
def is_bullish_engulfing(df, i):
    prev = df.iloc[i-1]
    curr = df.iloc[i]
    prev_bearish = prev['Close'] < prev['Open']
    curr_bullish = curr['Close'] > curr['Open']
    curr_engulfs = curr['Open'] < prev['Close'] and curr['Close'] > prev['Open']
    return prev_bearish and curr_bullish and curr_engulfs

engulfing_days = [nifty.index[i] for i in range(1, len(nifty)) if is_bullish_engulfing(nifty, i)]
print(f"Bullish engulfing days: {engulfing_days}")
```

This is how you begin to systematically test whether patterns actually work before trading them with real money.

---

**Previous:** [Lesson 01 — Markets 101](01-markets-101.md)
**Next:** [Lesson 03 — Chart Patterns](03-chart-patterns.md)
