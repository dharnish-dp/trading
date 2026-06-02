# Lesson 15 — Bollinger Bands & ATR

## Bollinger Bands

### What They Are

Bollinger Bands = SMA(20) ± 2 standard deviations of price.

```
Upper Band = SMA(20) + 2σ
Middle Band = SMA(20)
Lower Band = SMA(20) - 2σ
```

σ (standard deviation) measures how much price has varied. When price is volatile, bands widen. When quiet, bands narrow.

**Key insight:** 95% of price action occurs within ±2σ (2 standard deviations). When price reaches the upper or lower band, it is statistically at an extreme.

---

### The Squeeze (Most Important Setup)

When Bollinger Bands narrow significantly (bands almost touching), it signals that **volatility is contracting** and a large move is coming. The squeeze builds energy.

```
Normal width:
   ──────── upper band
   ──────── middle
   ──────── lower

Squeeze (bands narrowing):
   ──── upper band
  ───── middle
   ──── lower

After squeeze, bands expand dramatically in one direction = the breakout
```

**Trading the squeeze:**
1. Identify narrow bands (Bollinger Band Width indicator at a low)
2. Wait for price to break out of the squeeze
3. Direction of breakout = direction of trade
4. Target: at minimum, the expansion to the opposite band

### Band Walks (Trending Market Behavior)

In a strong trend, price can "walk" along the upper or lower band for extended periods. This is **normal and healthy** in trends.

- Price walking along upper band = strong bull trend, don't short it
- Price walking along lower band = strong bear trend, don't buy it

**Common mistake:** Selling every time price touches the upper band. Wrong in a trend.

### Mean Reversion (Range Market Behavior)

In a sideways market, price oscillates between the bands and reverts to the middle (SMA 20):
- Buy at lower band → target middle band
- Sell at upper band → target middle band

**Only valid when the middle band is flat (no slope).** When middle band is sloping, it's trending — don't use mean reversion.

### Bollinger Band Width
```
BBW = (Upper Band - Lower Band) / Middle Band
```
Low BBW = squeeze (low volatility) → breakout coming
High BBW = expanding (high volatility) → may be near exhaustion

---

## ATR (Average True Range)

### What ATR Measures

ATR measures **how much price moves on average** over a given period. It is a pure volatility measure — direction-neutral.

```
True Range = max of:
  1. Current High - Current Low
  2. |Current High - Previous Close|  (gap up measure)
  3. |Current Low - Previous Close|   (gap down measure)

ATR = Moving Average of True Range over n periods (default 14)
```

ATR in rupees/points: If Nifty ATR(14) on daily is 200 points, Nifty moves ~200 points per day on average.

---

### How to Use ATR (Critical Applications)

### 1. Position Sizing (Most Important)
ATR tells you how much the market moves. Use it to set stop-losses that respect market volatility:

```
Stop-loss distance = 1× to 2× ATR

Example:
BankNifty futures, ATR(14) daily = 400 points
Entry at 48,000
Stop: 48,000 - 400 = 47,600 (1×ATR stop)
```

This ensures your stop is not in the "noise zone" — it's placed at a level that would only be hit if something genuinely changed.

### 2. Target Setting
```
Target = Risk × R:R ratio

If risk (stop distance) = 1×ATR
Target for 1:2 R:R = 2×ATR from entry
```

### 3. Volatility-Based Entry
- High ATR (volatility expanding) = larger moves, more opportunity but higher risk
- Low ATR (volatility contracting) = Bollinger squeeze territory → watch for breakout

### 4. ATR Trailing Stop
Trails your stop-loss dynamically as trade moves in your favor:

```
Trailing stop = Highest High since entry - 2×ATR

As price moves up, highest high increases → stop moves up
If price reverses and drops more than 2×ATR from the peak → stop hits → exit
```

This is a professional trailing stop method — doesn't exit too early, but exits when trend reverses.

---

## ATR in Indian Markets

**Nifty ATR(14) daily** is typically 100–300 points depending on market conditions.
**BankNifty ATR(14) daily** is typically 400–800 points.

This directly translates to option pricing. High ATR = expensive options (high IV). Low ATR = cheap options (low IV).

**Rule of thumb:**
- ATR above 200 on Nifty daily = high volatility, options are expensive → favor options selling
- ATR below 100 on Nifty daily = low volatility → options are cheap → favor options buying

---

## Bollinger Bands + ATR Combined Strategy

```
Setup:
1. Bollinger Bands squeeze (bands narrow, BBW at 3-month low)
2. ATR also at multi-week low
3. Wait for breakout from squeeze
4. Enter on breakout direction
5. Stop: 1.5×ATR from entry
6. Target: 3×ATR from entry (1:2 R:R)
```

---

## Practical Exercise

Open TradingView → **Bank Nifty Daily** → Add Bollinger Bands + ATR.

1. Find the last 3 times BBands had a squeeze (narrow bands). What happened after?
2. Find 2 instances of price walking the upper band. What was the trend?
3. Check current ATR value. Based on this, what is a "normal" daily range for BankNifty today?
4. If you entered BankNifty at today's price, where would a 1.5×ATR stop be?

---

## Programmer Angle

```python
import pandas as pd
import numpy as np

def calculate_bollinger_bands(close, period=20, std_dev=2):
    sma = close.rolling(period).mean()
    std = close.rolling(period).std()
    upper = sma + std_dev * std
    lower = sma - std_dev * std
    bbw = (upper - lower) / sma  # Bandwidth
    return upper, sma, lower, bbw

def calculate_atr(df, period=14):
    high, low, close = df['High'], df['Low'], df['Close']
    tr = pd.concat([
        high - low,
        (high - close.shift()).abs(),
        (low - close.shift()).abs()
    ], axis=1).max(axis=1)
    return tr.rolling(period).mean()

def atr_trailing_stop(df, multiplier=2.0, period=14):
    """Calculate ATR-based trailing stop"""
    atr = calculate_atr(df, period)
    trailing_stop = pd.Series(index=df.index, dtype=float)
    
    for i in range(1, len(df)):
        new_stop = df['Close'].iloc[i] - multiplier * atr.iloc[i]
        trailing_stop.iloc[i] = max(new_stop, trailing_stop.iloc[i-1])
    
    return trailing_stop

import yfinance as yf
df = yf.download("^NSEBANK", period="6mo", interval="1d", progress=False)
upper, mid, lower, bbw = calculate_bollinger_bands(df['Close'])
atr = calculate_atr(df)

print(f"Current BBW: {bbw.iloc[-1]:.4f}")
print(f"Current ATR: {atr.iloc[-1]:.2f} points")
print(f"Suggested stop distance (1.5×ATR): {atr.iloc[-1]*1.5:.2f} points")
```

---

**Previous:** [Lesson 14 — MACD](14-macd.md)
**Next:** [Lesson 16 — VWAP](16-vwap.md)
