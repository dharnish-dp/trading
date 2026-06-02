# Lesson 13 — RSI (Relative Strength Index)

## What RSI Measures

RSI measures the **speed and magnitude of price changes** over a lookback period. It oscillates between 0 and 100.

```
RSI formula:
RS = Average Gain / Average Loss (over n periods, default 14)
RSI = 100 - (100 / (1 + RS))
```

**The output:**
- RSI near 100 = strong recent gains
- RSI near 0 = strong recent losses
- RSI at 50 = gains and losses roughly equal

---

## How Most Traders Use RSI (Wrong)

**The overbought/oversold myth:**
- RSI > 70 = overbought → "sell"
- RSI < 30 = oversold → "buy"

This is how textbooks teach it. This is how beginners lose money.

**Why it fails:** In strong trends, RSI can stay above 70 for weeks while price keeps rising. Selling every time RSI hits 70 in an uptrend means fighting the trend and missing the biggest moves.

---

## How Professionals Use RSI

### 1. RSI Divergence (The Real Edge)

**Bullish Divergence:** Price makes a lower low, but RSI makes a higher low.
```
Price:  Low₁ ────── Low₂  (Low₂ < Low₁, price falling)
RSI:    Low₁ ─────── Low₂  (RSI Low₂ > RSI Low₁, RSI rising)

Interpretation: Price is still going down, but selling momentum is weakening.
Buyers are increasingly absorbing supply at lower prices.
Result: Often precedes a significant reversal up.
```

**Bearish Divergence:** Price makes a higher high, but RSI makes a lower high.
```
Price:  High₁ ────── High₂  (High₂ > High₁, price rising)
RSI:    High₁ ─────── High₂  (RSI High₂ < RSI High₁, RSI falling)

Interpretation: Price still going up, but buying momentum is fading.
Sellers are increasingly appearing at higher prices.
Result: Often precedes a significant reversal down.
```

**How to trade divergence:**
1. Identify divergence on daily/4-hour chart
2. Wait for price action confirmation (reversal candle at key level)
3. Enter with confirmation, stop beyond the divergence extreme
4. Don't enter on divergence alone — needs confirmation

### 2. RSI Failure Swing (More Reliable Than Divergence)

**Bullish Failure Swing:**
1. RSI falls below 30
2. RSI bounces back above 30
3. RSI pulls back but holds above 30 (does not go below 30 again)
4. RSI breaks above its previous peak
→ Signal: buy

```
RSI:
    30 ─────────────────
         ↓        ↑
         ↓    ↑   ↑
         ↓ ↑  ↑   (failure swing — holds above 30)
```

**Bearish Failure Swing:** Mirror image — RSI above 70, fails to stay above 70 on re-test, breaks down through prior low.

### 3. RSI 50 as Trend Filter
- RSI above 50 = overall bullish momentum. Only take long signals.
- RSI below 50 = overall bearish momentum. Only take short signals or wait.

This simple filter eliminates trading against the momentum.

### 4. RSI Trend Lines
Draw trendlines on RSI itself (not just on price). When RSI breaks its own trendline, it often precedes price breaking its own trendline.

---

## RSI Settings for Different Timeframes

Default RSI is 14-period. Adjust based on trading style:

| Style | RSI Period | Why |
|-------|-----------|-----|
| Scalping (5-min) | 7 or 9 | More responsive |
| Intraday (15-min/1hr) | 14 (default) | Balanced |
| Swing (Daily) | 14 or 21 | Smoother, fewer false signals |
| Positional (Weekly) | 14 | Standard |

---

## RSI in Indian Markets Context

**Nifty and BankNifty behavior:**
- During strong bull phases, Nifty RSI on daily can stay 60–80 for months. Never short just because RSI is 70.
- During bear phases (like March 2020, October 2022), RSI can stay 20–40 for months. Never buy just because RSI is 30.

**Best use for Indian traders:**
1. RSI divergence on daily chart for swing trade reversal signals
2. RSI 50 as intraday trend filter
3. RSI failure swings as entry triggers

---

## Practical Exercise

Open TradingView → **HDFC Bank Daily chart**, add RSI(14).

1. Find 3 instances of bullish divergence (price lower low, RSI higher low)
2. Find 3 instances of bearish divergence
3. For each: Did price actually reverse? How soon?
4. Count the false divergences (divergence formed but price kept going)

This teaches you both the power and the limitation of divergence.

---

## Programmer Angle

```python
import pandas as pd
import numpy as np

def calculate_rsi(close, period=14):
    delta = close.diff()
    gain = delta.where(delta > 0, 0).rolling(period).mean()
    loss = (-delta.where(delta < 0, 0)).rolling(period).mean()
    rs = gain / loss
    return 100 - (100 / (1 + rs))

def find_rsi_divergence(df, rsi_period=14, lookback=5):
    """Find bullish and bearish RSI divergences"""
    df = df.copy()
    df['rsi'] = calculate_rsi(df['Close'], rsi_period)
    
    divergences = []
    
    for i in range(lookback*2, len(df)-1):
        # Check last two swing lows
        price_lows = []
        rsi_lows = []
        
        for j in range(i-lookback*2, i):
            if (df['Close'].iloc[j] <= df['Close'].iloc[j-1] and
                df['Close'].iloc[j] <= df['Close'].iloc[j+1]):
                price_lows.append((j, df['Close'].iloc[j], df['rsi'].iloc[j]))
        
        if len(price_lows) >= 2:
            p1, r1 = price_lows[-2][1], price_lows[-2][2]
            p2, r2 = price_lows[-1][1], price_lows[-1][2]
            
            # Bullish divergence: lower price low, higher RSI low
            if p2 < p1 and r2 > r1 and (r1 - r2) < -5:  # meaningful divergence only
                divergences.append({
                    'type': 'bullish',
                    'date': df.index[price_lows[-1][0]],
                    'price': p2,
                    'rsi': r2
                })
    
    return divergences
```

---

**Previous:** [Lesson 12 — Order Flow & Market Profile](../phase-3/12-order-flow-market-profile.md)
**Next:** [Lesson 14 — MACD](14-macd.md)
