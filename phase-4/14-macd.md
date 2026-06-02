# Lesson 14 — MACD

## What MACD Measures

MACD (Moving Average Convergence Divergence) measures the **momentum and direction of a trend** by comparing two EMAs.

```
MACD Line    = EMA(12) - EMA(26)
Signal Line  = EMA(9) of MACD Line
Histogram    = MACD Line - Signal Line
```

**What each component shows:**
- MACD Line: Current momentum (positive = recent prices rising faster than longer-term average)
- Signal Line: Smoothed momentum (moving average of MACD Line)
- Histogram: The gap between MACD and Signal Line — shows whether momentum is accelerating or decelerating

---

## How Most Traders Use MACD (Wrong)

**Signal line crossover:**
- MACD Line crosses above Signal Line = buy
- MACD Line crosses below Signal Line = sell

**Why this fails:** Like RSI overbought/oversold, signal line crossovers are too lagging. The move is already substantial before the crossover fires. In choppy/ranging markets, they whipsaw constantly.

---

## How to Use MACD Correctly

### 1. Histogram Momentum Reading (Most Useful)

**The histogram bars show acceleration/deceleration of momentum.**

```
Rising histogram bars (above zero): momentum accelerating up
→ If price also rising: healthy uptrend
→ Confirmation: don't fight it

Shrinking histogram bars (above zero): momentum decelerating
→ Uptrend losing steam. Don't add longs.

Histogram crossing zero (from positive to negative): 
→ Momentum shifted. Consider exits / defensive positioning.
```

**Divergence between histogram and price is the key signal:**

Histogram making lower peaks while price making higher peaks = **bearish divergence** (buying momentum weakening)
Histogram making higher troughs while price making lower troughs = **bullish divergence** (selling momentum weakening)

### 2. Zero Line as Trend Filter
- MACD Line above zero = intermediate-term uptrend (12 EMA above 26 EMA)
- MACD Line below zero = intermediate-term downtrend
- Use this to filter trade direction: only longs when MACD above zero, only shorts when below.

### 3. MACD Divergence (Works Well on Daily Charts)
Same concept as RSI divergence but using MACD histogram:

**Bullish MACD divergence:** Price makes lower low, MACD histogram makes higher low (less negative = selling pressure reducing).

**The entry rule:** Don't enter on the divergence itself — wait for:
1. MACD histogram to turn positive (cross above zero)
2. Or price to close above the previous swing high
3. Then enter with confirmed momentum

### 4. MACD + Price Action Confluence
Most powerful when MACD divergence aligns with:
- Key support/resistance level
- Bullish/bearish price action candle (pin bar, engulfing)
- Volume spike

---

## Common Mistakes

1. **Trading every signal-line crossover** — the most common mistake. These whipsaw in choppy markets and lag in trending ones. Use histogram momentum instead.
2. **Ignoring zero-line position** — a bullish crossover below the zero line is far weaker than one above it. Always note where the MACD line sits relative to zero.
3. **Using MACD on 1-min/5-min charts** — too much noise. MACD is reliable on 15-min and above.
4. **Acting on divergence without price action confirmation** — divergence can persist for many candles before reversal. Never enter on divergence alone.
5. **Using standard 12/26/9 blindly** — for Indian weekly options (5-day expiry), shorter settings like 5/13/1 can be more responsive. Test on your instrument.
6. **Confusing histogram with MACD line** — they tell different stories. Histogram = acceleration. MACD line = direction. Read them separately.

---

## MACD in Trending vs. Ranging Markets

```python
# MACD works well in:
# ✓ Strong trending markets (adds to conviction)
# ✓ Long timeframes (daily, weekly)

# MACD works poorly in:
# ✗ Sideways/ranging markets (whipsaws)
# ✗ Very short timeframes (noise dominated)

# Test: If price is in a tight range, disable MACD signals entirely.
# Use it only when price is clearly trending.
```

---

## Practical Exercise

Open TradingView → **Nifty 50 Daily**, add MACD(12, 26, 9).

1. Look at the MACD histogram over the last year. When did bars start shrinking before a significant price reversal?
2. Find 2 MACD divergences (histogram and price disagreeing)
3. For each divergence: did price reverse? How many candles after the divergence?
4. Check: When MACD was below zero, were short-side setups more reliable?

---

## Programmer Angle

```python
def calculate_macd(close, fast=12, slow=26, signal=9):
    ema_fast = close.ewm(span=fast).mean()
    ema_slow = close.ewm(span=slow).mean()
    macd_line = ema_fast - ema_slow
    signal_line = macd_line.ewm(span=signal).mean()
    histogram = macd_line - signal_line
    return macd_line, signal_line, histogram

def find_macd_divergence(df):
    macd, signal, hist = calculate_macd(df['Close'])
    df = df.copy()
    df['hist'] = hist
    
    bearish = []  # price HH + hist LL
    bullish = []  # price LL + hist HH
    
    for i in range(20, len(df)):
        price_window = df['Close'].iloc[i-20:i+1]
        hist_window = df['hist'].iloc[i-20:i+1]
        
        p_hi = price_window.idxmax()
        p_lo = price_window.idxmin()
        h_hi = hist_window.idxmax()
        h_lo = hist_window.idxmin()
        
        # Bearish: price at new high, histogram not at new high
        if p_hi == df.index[i] and hist_window[p_hi] < hist_window.max():
            bearish.append({'date': df.index[i], 'price': df['Close'].iloc[i]})
        
        # Bullish: price at new low, histogram not at new low
        if p_lo == df.index[i] and hist_window[p_lo] > hist_window.min():
            bullish.append({'date': df.index[i], 'price': df['Close'].iloc[i]})
    
    return bullish, bearish
```

---

**Previous:** [Lesson 13 — RSI](13-rsi.md)
**Next:** [Lesson 15 — Bollinger Bands & ATR](15-bollinger-atr.md)
