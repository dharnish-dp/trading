# Lesson 08 — Moving Averages

## What a Moving Average Is

A moving average (MA) is the **average price over a lookback period**, updated with each new candle.

```
10-period SMA at close of bar N = (Close[N] + Close[N-1] + ... + Close[N-9]) / 10
```

It smooths out noise and shows you the underlying trend direction. But by nature it is **lagging** — it shows where price has been, not where it's going.

---

## SMA vs EMA

### Simple Moving Average (SMA)
Equal weight to every period in the window.
```
SMA(10) = average of last 10 closes
```
Slower to react. Good for identifying major trend.

### Exponential Moving Average (EMA)
More weight to recent prices, less weight to older ones.
```
EMA = previous_EMA + multiplier × (current_close - previous_EMA)
multiplier = 2 / (period + 1)
```
Faster to react to new price action. Professional traders prefer EMA.

**Which to use:** EMA for trading (more responsive). SMA for identifying long-term levels (200 SMA is the institutional benchmark).

---

## The Key Moving Averages

| MA | What It Represents | Primary Use |
|----|--------------------|------------|
| EMA 9 | Very short-term momentum | Scalping, intraday |
| EMA 20/21 | Short-term trend | Swing trade entries |
| EMA 50 | Intermediate trend | Pullback support/resistance |
| SMA 100 | Medium-long term | Major institutional level |
| SMA 200 | Long-term trend | The most watched institutional MA |

---

## The 200 SMA: Institutional Dividing Line

The 200-day SMA is the most important moving average in the world. Institutions worldwide use it as the dividing line between bull and bear market positioning.

```
Price > 200 SMA AND 200 SMA sloping up = Bull territory
  → Institutions are net buyers
  → Pullbacks are buying opportunities

Price < 200 SMA AND 200 SMA sloping down = Bear territory
  → Institutions are net sellers
  → Rallies are selling opportunities
```

**Golden Cross:** 50 SMA crosses above 200 SMA from below = major bullish signal (delayed, but historically reliable for long-term trend change).

**Death Cross:** 50 SMA crosses below 200 SMA from above = major bearish signal.

---

## How Professionals Actually Use MAs

### Wrong Way (beginners)
- Buy when short MA crosses above long MA (crossover)
- These crossover signals lag too much — by the time they fire, the move is mostly done

### Right Way (professionals)

#### 1. Dynamic Support/Resistance
In a trending market, price pulls back to the EMA and bounces. The EMA acts as a moving floor (in uptrend) or ceiling (in downtrend).

```
EMA 21 as dynamic support in uptrend:
   ↗ ↘↗ ↘↗ ↘↗
Each dip touches ~EMA 21 then resumes up

Entry: When price touches EMA 21 in uptrend + confirming candle
Stop: Below EMA 21 (if it breaks, trend is weakening)
```

#### 2. EMA Slope as Trend Filter
Use the EMA slope, not its crossing:
- EMA 20 pointing up steeply = strong uptrend, buy dips
- EMA 20 flat = sideways, use range strategies
- EMA 20 pointing down = downtrend, sell rallies

#### 3. EMA Spacing (Ribbon)
Stack EMA 9, 21, 50, 200. When they are spread apart and ordered (9 > 21 > 50 > 200 for uptrend) = strong trend. When they converge = trend weakening or consolidation.

#### 4. Price vs 200 SMA as Market Filter
Only take longs when price is above 200 SMA. Only take shorts when price is below 200 SMA. Simple rule that filters a huge amount of bad trades.

---

## EMA Crossover Systems (and Their Limitations)

The 9/21 EMA crossover is popular in India. When EMA 9 crosses above EMA 21 = buy signal.

**The problem:** In sideways/choppy markets, price oscillates above and below both EMAs, generating many false signals (whipsaws).

**Solution:** Add a trend filter. Only take crossover signals when:
- Price is above 200 SMA (long signals only)
- The EMAs are not too close together (trend exists)
- Volume is above average on the crossover

```python
def ema_crossover_filtered(df):
    """EMA 9/21 crossover with 200 SMA trend filter"""
    df['ema9'] = df['Close'].ewm(span=9).mean()
    df['ema21'] = df['Close'].ewm(span=21).mean()
    df['sma200'] = df['Close'].rolling(200).mean()
    
    signals = []
    for i in range(1, len(df)):
        prev_above = df['ema9'].iloc[i-1] > df['ema21'].iloc[i-1]
        curr_above = df['ema9'].iloc[i] > df['ema21'].iloc[i]
        above_200 = df['Close'].iloc[i] > df['sma200'].iloc[i]
        
        if not prev_above and curr_above and above_200:
            signals.append({'date': df.index[i], 'signal': 'BUY', 'price': df['Close'].iloc[i]})
        elif prev_above and not curr_above and not above_200:
            signals.append({'date': df.index[i], 'signal': 'SELL', 'price': df['Close'].iloc[i]})
    
    return signals
```

---

## VWAP as an Intraday MA (Preview)

VWAP (Volume Weighted Average Price) is the intraday equivalent of a moving average, but weighted by volume. It resets every day. Used heavily by institutional traders.

- Price above VWAP = intraday bullish
- Price below VWAP = intraday bearish
- VWAP acts as dynamic S/R throughout the day

Full coverage in Lesson 16.

---

## MA on Different Timeframes — What Changes

The same EMA period behaves differently on different timeframes because the underlying time changes:

| EMA 20 on... | Represents |
|-------------|-----------|
| 5-minute | Last 100 minutes of price action |
| 1-hour | Last 20 hours (~2.5 trading days) |
| Daily | Last 20 trading days (~1 month) |
| Weekly | Last 20 weeks (~5 months) |

When EMA 20 Daily and EMA 20 Weekly both slope up = double confirmation.

---

## Common MA Strategies for Indian Markets

### Strategy 1: Buy the 50 EMA Pullback (Daily)
1. Identify a strong uptrend on daily chart (price above 200 SMA, trending up)
2. Wait for price to pull back to EMA 50
3. Look for a reversal candle at EMA 50 (hammer, bullish engulfing)
4. Enter with stop below the candle's low
5. Target: previous high

### Strategy 2: EMA 9 as Trailing Stop (Intraday)
1. Enter a trending intraday move
2. After entry, keep EMA 9 as dynamic trailing stop
3. Exit when price closes below EMA 9
4. This lets you stay in trending moves without exiting too early

---

## Moving Average Myths

**Myth 1: The 200 SMA is a magic number.**
It's not magic — it works because everyone uses it. Self-fulfilling prophecy. Knowing this, you can also fade it when the setup is right.

**Myth 2: MA crossovers are reliable trading signals.**
They are lagging and whipsaw in ranging markets. Crossovers are tools for confirmation, not standalone signals.

**Myth 3: More MAs = better analysis.**
Having 10 MAs on a chart creates confusion. Use 2–3 MAs with clear purpose. Less is more.

---

## Practical Exercise

Open TradingView → **Nifty 50 Daily chart**.

1. Add EMA 9, EMA 21, EMA 50, SMA 200 (all different colors)
2. Look back 2 years. Identify periods where:
   - Price was above 200 SMA (uptrend mode)
   - Price pulled back to EMA 50 and bounced
   - EMA 9 crossed above EMA 21
3. Count how many of those EMA 9/21 crossovers gave profitable signals
4. Were the ones above 200 SMA more profitable than the ones below?
5. Now look at the current chart. What is the MA structure saying?

---

**Previous:** [Lesson 07 — Volume and OI](07-volume-and-oi.md)
**Next:** [Lesson 09 — Supply & Demand Zones](../phase-3/09-supply-demand-zones.md)
