# Lesson 05 — Support & Resistance

## What S/R Actually Is

Support and resistance are **price levels where significant buying or selling has historically occurred** — so much that price memory exists at those levels. When price returns to those levels, traders who bought/sold there before react again.

**The psychological mechanism:**
- Trader A bought at ₹200, price went up. Now price returns to ₹200 — they buy again (it "worked before")
- Trader B sold at ₹200 the first time and was wrong (price didn't fall). Price returns — they take their original loss or don't sell (reducing supply)
- These behaviors together create a self-fulfilling prophecy at the level

This is why S/R works — not magic, but collective memory.

---

## Support

A price level where **demand is historically strong enough to stop a decline.**

```
Price falling:
  ↓
  ↓
──────  ← Support: buyers stepped in here before, likely to again
  ↑ (price bounces)
```

Support is a **floor.** Below it, sellers dominate. At it, buyers assert themselves.

---

## Resistance

A price level where **supply is historically strong enough to stop a rally.**

```
  ↑ (price approaches)
──────  ← Resistance: sellers stepped in here before, likely to again
  ↓
  ↓
```

Resistance is a **ceiling.** Above it, buyers dominate. At it, sellers assert themselves.

---

## Role Reversal (Critical Concept)

Once support breaks, it becomes resistance. Once resistance breaks, it becomes support.

```
──────  ← was resistance at ₹500
  ↑ (price breaks through)
  ↑
──────  ← this same ₹500 level is now SUPPORT
  ↓ (price pulls back to test)
  ↑ (price bounces from new support)
```

**Why:** Traders who bought at ₹500 (when it was resistance and they were wrong) are now sitting at breakeven. When price returns to ₹500 from above, they "get out at breakeven" = selling pressure. This selling pressure is weaker than the original = price bounces.

This is one of the most reliable phenomena in all of technical analysis. Every time you see a key level, ask: "Was this resistance before? Is it now support?"

---

## How to Draw S/R Correctly

### Rules for Drawing Levels

1. **Use candle bodies, not wicks** for the primary level
   - Bodies = where price closed/opened = real conviction
   - Wicks = price tested but was rejected = the level with a buffer zone
   
2. **A level needs at least 2 touches** to be valid
   - One touch = coincidence
   - Two touches = pattern
   - Three+ touches = very strong level

3. **More recent touches matter more** than older ones

4. **Higher timeframe levels > lower timeframe levels**
   - A daily S/R level will hold stronger than a 15-min level

5. **Draw zones, not lines**
   - Price rarely turns at an exact price to the rupee
   - Draw a zone (e.g., ₹490–₹510) not a single line at ₹500

### Common Mistake
Drawing too many lines. If you have 20 lines on a chart, none of them mean anything. The rule: **on any given timeframe, there should be no more than 3–5 key levels that truly matter.** Be selective.

---

## Types of Support and Resistance

### Horizontal S/R
The most common. Flat levels where price has bounced multiple times.

### Psychological Levels (Round Numbers)
Nifty at 22,000, 22,500, 23,000. Bank Nifty at 50,000, 51,000. Stocks at ₹100, ₹500, ₹1,000.

Round numbers create S/R naturally because:
- Institutional orders are placed there (limit orders at round numbers)
- Retail traders think in round numbers
- Stop-losses cluster there

Always be aware of the nearest round number. Price frequently stalls there.

### Trendline S/R
Diagonal lines connecting highs (resistance trendline) or lows (support trendline). Less reliable than horizontal because they require interpretation.

### Moving Average S/R
The 50 EMA and 200 EMA act as dynamic support/resistance. Especially strong on daily charts. 
- Price above 200 EMA + 200 EMA is sloping up = structurally bullish
- Price uses 50 EMA as dynamic support in trending markets

### Previous Day High/Low (PDH/PDL)
Extremely important for intraday traders. The previous day's high and low become key reference levels for the next day. Breakout above PDH = bullish signal. Break below PDL = bearish.

### 52-Week High/Low
For stocks, the 52-week high is major resistance. First time a stock breaks its 52-week high = massive bullish signal (all short sellers forced out, all long holders profitable = no selling pressure above).

---

## Strength of a Level

Not all S/R levels are equal. A level is stronger when:

| Factor | Stronger | Weaker |
|--------|---------|-------|
| Number of touches | 4+ | 2 |
| Timeframe | Weekly/Daily | 15-min |
| Volume at level | High volume bounces | Low volume |
| Time since last test | Recent | Years ago |
| Role reversal | Yes (was opposite role) | No |
| Confluence with other factors | MA + round number + prior high | Standalone |

---

## S/R in Context of Trend

```
In an uptrend:
  - Support levels hold (buyers buy dips)
  - Resistance levels break (buyers are stronger)
  - TRADE: Buy at support, target next resistance

In a downtrend:
  - Resistance levels hold (sellers sell rallies)
  - Support levels break (sellers are stronger)
  - TRADE: Sell/short at resistance, target next support

In a range (sideways):
  - Both S and R hold repeatedly
  - TRADE: Buy at support, sell at resistance
  - Exit when price approaches the opposite level
```

---

## Breakout vs. Fake Breakout

**True breakout:** Price closes convincingly beyond S/R level with high volume. Sustained move follows.

**Fake breakout (fakeout/stop hunt):** Price briefly exceeds level, triggers stop-losses, then reverses.

```
Fakeout example:
──────── ← resistance at ₹500
   ↑  (candle wick briefly to ₹505)
   ↓  (closes back below ₹500)
```

**How to filter fakeouts:**
1. Wait for candle to close beyond the level (don't enter on a wick)
2. Volume should be elevated on the breakout candle
3. Retest: often price will break, pull back to test the level, then continue. Enter on the retest.

---

## Confluence: The Power of Multiple S/R Factors

The most reliable trades happen when multiple S/R factors align at the same level.

```
Example — Bank Nifty at 48,500:
  ✓ Previous week's high (weekly S/R level)
  ✓ Round number
  ✓ 50 EMA on daily chart is at 48,480
  ✓ Last time price was here, it bounced strongly (role reversal as support)

= Very high probability support zone
= High confidence buy setup near this level with stop below it
```

---

## Practical Exercise

**Stock selection:** Pick HDFC Bank, ICICI Bank, or Reliance.

1. Open Daily chart on TradingView
2. Look back 1 year. Draw only the **3 most significant horizontal levels** — ones that have 3+ touches
3. Identify role reversals (was resistance, became support)
4. Now drop to 1-hour chart. Find 2 levels on the hourly that align with daily levels
5. Mark the nearest round numbers on the chart
6. On today's chart, identify: where is price relative to these levels?

**Output:** Your chart should have no more than 5 clean lines with clear markings.

---

## Programmer Angle

```python
import yfinance as yf
import numpy as np

def find_support_resistance_levels(symbol, period="1y", interval="1d", min_touches=2):
    df = yf.download(symbol, period=period, interval=interval, progress=False)
    
    # Find local highs and lows
    highs = []
    lows = []
    
    for i in range(2, len(df)-2):
        # Local high: higher than 2 bars on each side
        if (df['High'].iloc[i] > df['High'].iloc[i-1] and 
            df['High'].iloc[i] > df['High'].iloc[i-2] and
            df['High'].iloc[i] > df['High'].iloc[i+1] and 
            df['High'].iloc[i] > df['High'].iloc[i+2]):
            highs.append(df['High'].iloc[i])
        
        # Local low
        if (df['Low'].iloc[i] < df['Low'].iloc[i-1] and 
            df['Low'].iloc[i] < df['Low'].iloc[i-2] and
            df['Low'].iloc[i] < df['Low'].iloc[i+1] and 
            df['Low'].iloc[i] < df['Low'].iloc[i+2]):
            lows.append(df['Low'].iloc[i])
    
    # Cluster nearby levels (within 0.5% of each other)
    def cluster_levels(levels, tolerance=0.005):
        levels = sorted(levels)
        clusters = []
        current_cluster = [levels[0]]
        
        for level in levels[1:]:
            if abs(level - current_cluster[0]) / current_cluster[0] <= tolerance:
                current_cluster.append(level)
            else:
                clusters.append(np.mean(current_cluster))
                current_cluster = [level]
        
        clusters.append(np.mean(current_cluster))
        return clusters
    
    # Only return levels with enough "touches" (similar to min_touches concept)
    all_levels = highs + lows
    clusters = cluster_levels(all_levels)
    
    # Count touches for each cluster
    significant = []
    for lvl in clusters:
        touches = sum(1 for l in all_levels if abs(l - lvl) / lvl <= 0.005)
        if touches >= min_touches:
            significant.append((round(lvl, 2), touches))
    
    return sorted(significant, key=lambda x: x[1], reverse=True)

levels = find_support_resistance_levels("HDFCBANK.NS")
print("Key levels (price, touches):", levels[:5])
```

---

**Previous:** [Lesson 04 — Timeframe Theory](../phase-1/04-timeframe-theory.md)
**Next:** [Lesson 06 — Trend Structure](06-trend-structure.md)
