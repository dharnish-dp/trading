# Lesson 10 — Price Action Trading

## What Is Price Action Trading?

Price action = reading the market using only **price** (and optionally volume), with no indicators. No RSI, no MACD, no Bollinger Bands.

The argument for pure price action:
- All indicators are derived from price — they tell you nothing price doesn't already show, just delayed
- Clean charts reduce cognitive load → better decisions
- Institutions don't trade based on retail indicators — they leave footprints in price itself

The reality: Price action and indicators are complementary. Mastering price action makes you a better trader regardless of what tools you use.

---

## Core Price Action Concepts

### 1. Swing Points
The building blocks of price action. Every significant turn in price is a swing high or swing low.

```
Swing High = a bar whose high is higher than the bars immediately before and after it
Swing Low  = a bar whose low is lower than the bars immediately before and after it
```

Connect swing highs: resistance/supply trendline
Connect swing lows: support/demand trendline

### 2. Inside Bar
A candle whose high/low range is completely within the previous candle's range.

```
Preceding bar: High=200, Low=190  (range = 10)
Inside bar:    High=198, Low=192  (range = 6, inside previous)
```

**What it means:** The market is pausing. Energy is coiling. The direction of the next break = likely direction of the move.

**Trade:** Buy breakout above inside bar's high (with stop below its low) or sell breakout below its low (stop above its high). Best after a trending move.

### 3. Outside Bar (Engulfing)
A candle that completely engulfs the previous candle's range.

```
Preceding bar: High=195, Low=193
Outside bar:   High=200, Low=188  (engulfs previous entirely)
```

Shows explosive energy/volatility. Outside bar following a consolidation = breakout move.

### 4. Pin Bar (Hammer/Shooting Star)
Long wick, small body. Shows rejection of a price level.

```
Pin bar with long lower wick:
   ─┐
    │  (small body)
    │
    │  (long wick)
    │
```

At support: buyers rejected seller's push → bullish.
At resistance: sellers rejected buyer's push → bearish.

**Quality pin bar criteria:**
- Wick should be at least 2/3 of total candle length
- Small or no opposing wick (the rejection is clean)
- Located at a significant S/R level or S&D zone

### 5. Fakey Pattern
Inside bar that breaks one way, then reverses back (false breakout).

```
Main bar → Inside bar → breaks above IB high (fake breakout)
                     → reverses and closes below IB low (the fakey)
```

Fakey is a strong signal because: all the traders who bought the false breakout are now trapped and must sell → fuels the real move down.

---

## Reading the Bar-by-Bar Story

Price action is a story. Each candle is a sentence. Read them in sequence.

**Example story (uptrend):**
```
Bar 1: Large green bar → buyers take control
Bar 2: Small red bar → sellers try to respond, fail
Bar 3: Green bar closes above bar 1's high → buyers still dominant
Bar 4: Inside bar → pause, energy coiling
Bar 5: Green bar breaks above bar 4's high → buyers resume, continuation
```

**Red flag story:**
```
Bar 1: Large green bar → buyers take control
Bar 2: Large red bar, engulfs bar 1 → sellers respond aggressively
Bar 3: Small bar → indecision
Bar 4: Red bar breaks below bar 2's low → sellers winning
→ Do not buy here. Wait for clearer bullish setup.
```

Reading this narrative is what separates a professional from a pattern-matcher.

---

## Price Action in a Trend

### Buying Pullbacks in an Uptrend
The cleanest trades. Wait for:
1. Established uptrend (HH + HL structure)
2. Price pulls back to support (key level, EMA, demand zone)
3. Reversal signal at that level (pin bar, bullish engulfing, inside bar)
4. Enter on confirmation, stop below the reversal candle's low

```
         Resistance to break
      ↗   ─────────────────
     /    
    /  \   ← pullback to support (HL forming)
   /    \─/  ← pin bar / engulfing here → entry
  /
Support level
```

### Shorting Rallies in a Downtrend
Mirror image. Rally to resistance → rejection candle → enter short, stop above the candle's high.

---

## Price Action Confluence

Strongest trades occur when multiple price action elements align:

```
✓ Pin bar (rejection candle)
✓ At a key support level (horizontal S/R)
✓ In a demand zone (S&D zone)
✓ At EMA 50 (dynamic support)
✓ In the direction of daily trend
✓ Volume spike on the pin bar

= Extremely high confidence setup
```

The more confluence, the higher the probability. This is your checklist before every trade.

---

## Common Price Action Setups

### The 1-2-3 Pattern
```
1 = swing point (high or low)
2 = break of prior swing (potential trend change)
3 = retest of the break level (entry point)

Example of 1-2-3 bullish:
   ↑ (1 = low)
    \ 
     ↑ (price rallies, breaks prior high = point 2)
      \  
       \  (pulls back to test the breakout = point 3 → enter long)
        ↑ (continues up)
```

Clean, reliable, and mechanical enough to trade systematically.

### The 2-Bar Reversal
Two consecutive bars where the second engulfs the first in the opposite direction at a key level. Bullish 2-bar: red bar followed by a green bar that closes above the red bar's high.

### The Gap Fill Trade
Price gaps up or down at open. If the gap is on low volume and against the broader trend, it often fills. Trade back toward the gap level.

---

## Price Action Without Indicators: The Pure Chart

**Step 1:** Turn off all indicators. Blank chart with candles only.
**Step 2:** Draw only S/R levels (no more than 5).
**Step 3:** Ask: What is price doing? Trending, ranging, reversing?
**Step 4:** Where is price within the context of those levels?
**Step 5:** What is the most recent candle structure saying?

After doing this daily for 3 months, you will read charts faster and more accurately than most indicator-based traders.

---

## Practical Exercise

Open TradingView → **Nifty 50 15-minute chart, today's session**.

1. Remove all indicators
2. Draw today's key levels (PDH, PDL, pre-market range if visible)
3. Label each candle: trend candle, inside bar, pin bar, outside bar
4. Find the best price action setup that occurred today (even if you wouldn't have entered it live)
5. What was the entry, stop, and target for that setup?

Do this daily. After 20 days you will see patterns you couldn't see before.

---

## Programmer Angle

```python
def detect_pin_bars(df, min_wick_ratio=0.6):
    """
    Detect pin bars (candles with long wick and small body).
    wick_ratio = wick / total_range
    """
    results = []
    
    for i in range(len(df)):
        o = df['Open'].iloc[i]
        h = df['High'].iloc[i]
        l = df['Low'].iloc[i]
        c = df['Close'].iloc[i]
        
        total_range = h - l
        if total_range == 0:
            continue
        
        body = abs(c - o)
        upper_wick = h - max(o, c)
        lower_wick = min(o, c) - l
        
        # Bullish pin bar: long lower wick
        if lower_wick / total_range >= min_wick_ratio and body / total_range < 0.3:
            results.append({
                'date': df.index[i],
                'type': 'bullish_pin',
                'price': l,  # entry above this
                'stop': l * 0.998  # just below the wick
            })
        
        # Bearish pin bar: long upper wick
        elif upper_wick / total_range >= min_wick_ratio and body / total_range < 0.3:
            results.append({
                'date': df.index[i],
                'type': 'bearish_pin',
                'price': h,
                'stop': h * 1.002
            })
    
    return results
```

---

**Previous:** [Lesson 09 — Supply & Demand Zones](09-supply-demand-zones.md)
**Next:** [Lesson 11 — Wyckoff Method](11-wyckoff-method.md)
