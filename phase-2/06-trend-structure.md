# Lesson 06 — Trend Structure

## What a Trend Actually Is

Most people say "price is going up" = uptrend. That's not precise enough to trade. A trend is defined by **structure** — a specific pattern of highs and lows that tells you who is in control.

**Charles Dow defined this in 1902 and it still works because human behavior hasn't changed.**

---

## The Structure Definition of a Trend

### Uptrend = Higher Highs (HH) + Higher Lows (HL)
```
         HH2
        /
   HH1 /
  /   HL1
HL0
```
Each rally makes a **higher high** than the last. Each pullback makes a **higher low** than the last. Buyers are in control — they're willing to buy at higher and higher prices.

### Downtrend = Lower Highs (LH) + Lower Lows (LL)
```
LH0
   \
   LH1\
        LL1
           \
           LL2
```
Each rally fails at a **lower high** than the last. Each drop makes a **lower low**. Sellers in control.

### Sideways (Range/Consolidation)
Price oscillates between similar highs and similar lows. No structural progression. Neither buyers nor sellers winning.

---

## Why This Matters for Trading

**Rule:** Trade in the direction of the trend on the timeframe above yours.

If daily is uptrending (HH+HL) and you're looking for entries on the 1-hour:
- Buy when 1-hour pulls back to support (potential HL forming)
- Don't sell short (you're fighting the daily trend)

**The trend is your probability edge.** An uptrend means there are more buyers than sellers. Going long in an uptrend gives you statistical advantage.

---

## Market Phases (Wyckoff Simplified)

All markets cycle through four phases. Understanding which phase you're in determines what strategy applies.

```
Accumulation → Markup → Distribution → Markdown
    ────            ↗↗↗↗↗            ────            ↘↘↘↘↘
```

### 1. Accumulation (Sideways after downtrend)
Smart money (institutions) is quietly buying. Price looks boring. Most retail traders ignore it or give up. Volume is low but increasing gradually.

**What to do:** Be patient. Look for breakout signals. Don't short.

### 2. Markup (Uptrend)
Strong uptrend. HH and HL structure. Volume expands. Retail traders start buying. Media turns positive.

**What to do:** Buy the pullbacks (HLs). Trend-following setups work here.

### 3. Distribution (Sideways after uptrend)
Smart money is selling their accumulated positions to retail buyers. Price looks choppy. Both bulls and bears fighting. Volume spikes on big candles but price doesn't go anywhere.

**What to do:** Stop buying. Look for topping signals. Take profits.

### 4. Markdown (Downtrend)
Strong downtrend. LH and LL structure. Volume expands on down candles. Media turns negative.

**What to do:** Don't buy (catching falling knives). Short the rallies (LHs) if you're comfortable shorting. Or just wait for accumulation to begin again.

---

## How Trends End: Break of Structure (BOS)

A trend doesn't end with one bad candle. It ends when structure breaks.

### Uptrend to Downtrend Transition
```
         HH
        /  \
   HH1 /    \
  /   HL1    LH  ← lower high (first warning)
HL0            \
                ↓ (price breaks below HL1)  ← Break of Structure
```

**Break of Structure (BOS):** When price breaks below the most recent Higher Low in an uptrend, the uptrend structure is broken. This doesn't guarantee a downtrend has started, but the uptrend is compromised.

After BOS, wait for confirmation:
1. Lower Low forms below the BOS
2. Lower High forms on the rally
3. Now you have LH + LL = confirmed downtrend

---

## Change of Character (CHoCH)

A subtle but powerful concept. In an uptrend, every pullback is small and quick. When suddenly there's a **large aggressive down move**, even if price recovers, that shows character change — bears are getting stronger.

```
Uptrend with small pullbacks:
   ↗ ↘↗ ↘↗ ↘↗
Normal, healthy, buyers dominating

Change of character:
   ↗ ↘↗ ↘↗ ↘↘↘↘  ← big sudden drop
Now something is different. Sellers just showed up aggressively.
```

CHoCH before BOS is the earliest warning. BOS is the confirmation.

---

## Trend Strength

Not all trends are equally strong. Measure trend strength by:

### 1. Angle of the Trend
Steep = strong (but unsustainable). Shallow = weak but sustainable.

### 2. Momentum of Impulse vs Correction Legs
```
Strong uptrend:         Weak uptrend:
  ↗↗ (3 candles up)       ↗ (1 candle up)
  ↘ (1 candle down)       ↘↘↘ (3 candles down)
```
If the up-legs are bigger and faster than the down-legs = strong uptrend.
If corrections are equal to or larger than impulses = trend weakening.

### 3. Volume
Higher volume on impulse legs vs. lower volume on correction legs = strong trend.

---

## Trend vs. Noise

A common mistake: calling every small price move a "trend reversal."

**Filter rule:** On daily charts, a trend reversal requires the price to:
1. Break the previous swing high/low
2. Form at least one confirmed new swing in the new direction

A single red candle after 10 green candles is a **pullback**, not a reversal. Until structure breaks, assume the trend continues.

---

## Nifty/BankNifty Market Phases — Practical Application

Indian indices have been in broad uptrends over long periods, with corrections and consolidation phases in between. Before any trade:

1. Open NSE Nifty weekly chart
2. Identify current phase: markup, distribution, accumulation, or markdown
3. Open daily chart — what is the daily trend doing within the weekly phase?
4. Adjust your bias accordingly

Example reading:
```
Weekly: Uptrend (markup phase), currently in pullback
Daily: Short-term downtrend within weekly pullback
1-hour: Forming potential higher low

Action: Wait for 1-hour to show first higher high → then buy
```

---

## Dow Theory Tenets (Still Valid)

1. The averages discount everything (price reflects all known information)
2. There are three trends: primary (months-years), secondary (weeks), minor (days)
3. Primary trends have three phases (accumulation, public participation, distribution)
4. The averages must confirm each other (Nifty and broader market should agree)
5. Volume must confirm the trend
6. A trend is in force until it reverses (don't fight the trend)

---

## Practical Exercise

Open **Bank Nifty Daily chart** on TradingView, go back 3 years.

1. Label all swing highs and lows (not every candle — only major turning points)
2. Color each swing: HH, HL, LH, LL
3. Identify all four market phases across the 3 years
4. Find at least 2 Break of Structure events — what happened after?
5. Draw today's current structure. What phase is it in?

This exercise trains your eye to see structure before patterns. Structure is the foundation.

---

## Programmer Angle

```python
import yfinance as yf
import numpy as np

def identify_swing_structure(df, lookback=5):
    """Identify swing highs and lows"""
    swings = []
    
    for i in range(lookback, len(df) - lookback):
        # Swing high: highest point in window
        if df['High'].iloc[i] == df['High'].iloc[i-lookback:i+lookback+1].max():
            swings.append({'index': i, 'price': df['High'].iloc[i], 'type': 'swing_high', 'date': df.index[i]})
        
        # Swing low: lowest point in window
        if df['Low'].iloc[i] == df['Low'].iloc[i-lookback:i+lookback+1].min():
            swings.append({'index': i, 'price': df['Low'].iloc[i], 'type': 'swing_low', 'date': df.index[i]})
    
    # Sort by index
    swings = sorted(swings, key=lambda x: x['index'])
    
    # Determine trend structure
    highs = [s for s in swings if s['type'] == 'swing_high']
    lows = [s for s in swings if s['type'] == 'swing_low']
    
    trend = "undefined"
    if len(highs) >= 2 and len(lows) >= 2:
        hh = highs[-1]['price'] > highs[-2]['price']  # Higher High
        hl = lows[-1]['price'] > lows[-2]['price']    # Higher Low
        
        if hh and hl:
            trend = "uptrend (HH+HL)"
        elif not hh and not hl:
            trend = "downtrend (LH+LL)"
        else:
            trend = "sideways / transition"
    
    return trend, swings

df = yf.download("^NSEI", period="6mo", interval="1d", progress=False)
trend, swings = identify_swing_structure(df)
print(f"Current Nifty structure: {trend}")
print(f"Last 4 swings: {[(s['type'], round(s['price'],0), str(s['date'])[:10]) for s in swings[-4:]]}")
```

---

**Previous:** [Lesson 05 — Support & Resistance](05-support-resistance.md)
**Next:** [Lesson 07 — Volume Analysis](07-volume-and-oi.md)
