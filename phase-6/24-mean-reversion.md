# Lesson 24 — Mean Reversion Setups

## What Mean Reversion Is

Mean reversion is the tendency of price to return to its average after an extreme deviation. Markets oscillate — they don't move in one direction forever. After an extreme move, a "rubber band" effect pulls price back.

**Statistical basis:** If price is 3 standard deviations from its mean, it is at a rare extreme. The probability of further extension decreases; the probability of reversion increases.

---

## When Mean Reversion Works

```
✓ Ranging/sideways market (no clear trend)
✓ High-IV environment (options are expensive, premium selling works)
✓ Price at extremes of a well-defined range
✓ Daily/weekly timeframe for stock trades
✓ Intraday for index with VWAP bands

✗ Strong trending market (mean reversion buyer gets run over)
✗ News-driven moves (fundamental shift, not noise)
✗ After a trend change (new trend forming, don't fade it)
```

**The single most important rule:** Always confirm the market is ranging before applying mean reversion. A 200 SMA that is flat (no slope) is your primary confirmation.

---

## Setup 1: RSI Extreme Reversion (Daily Swing)

### Rules
1. Identify stock/index in a clear sideways range (200 SMA flat ± 3%)
2. RSI drops below 30 (oversold extreme)
3. Look for reversal candle at support or demand zone
4. Entry: buy on close of reversal candle
5. Stop: below the reversal candle's low
6. Target: midpoint of range (EMA 20), then range high

**The 30-70 RSI Range Strategy:**
In a ranging market, RSI oscillates between roughly 30 and 70. Trade the extremes:
- RSI at 30 + support → buy
- RSI at 70 + resistance → sell short

---

## Setup 2: Bollinger Band Extreme (Intraday/Swing)

### Rules
1. Flat Bollinger mid-band (EMA 20 is not sloping — ranging)
2. Price touches lower Bollinger Band (oversold)
3. Reversal candle at lower band
4. Entry: buy on candle close
5. Stop: below the candle's low (at or beyond lower band)
6. Target: mid-band (EMA 20), then upper band

### Important: Double-check slope
Before entering, look at the BB mid-band:
- Flat → ranging → mean reversion valid
- Sloping up steeply → trending → don't buy lower band, use trend pullback instead
- Sloping down steeply → downtrend → don't buy lower band (knife)

---

## Setup 3: Overnight Gap Fade

Indian market gaps open frequently. Many gaps are driven by overnight news that is already priced in. These often fill intraday — the gap fades.

### Rules
1. Nifty/BankNifty gaps up or down > 0.5% at open
2. **Fade signal:** The first 5-minute candle fails to continue in gap direction
3. Price reverses from the gap open within 15–30 minutes
4. Enter in the fill direction (gap up → enter short toward previous close)
5. Stop: above gap open (for gap up fade)
6. Target: partial or full gap fill

**Gap fade validity checklist:**
- ✓ Gap < 1.5% (larger gaps are harder to fill)
- ✓ No major news event driving the gap (check economic calendar)
- ✓ First 15-min candle reverses (shows direction intent)
- ✓ India VIX not spiking (high VIX = directional, not fading day)

---

## Setup 4: Deviation from 200 SMA Reversion (Stocks)

For long-term swing traders.

### Rules
1. Stock that has been trending upward long-term (above 200 SMA)
2. Sudden sharp sell-off: stock drops 15–25% in 1–3 weeks (earnings miss, sector rotation, etc.)
3. Check: is the long-term bull thesis still intact? (earnings trend, business fundamentals)
4. If yes: Look for first reversal signal after the drop
5. Enter with 200 SMA as medium-term target

**This is a mean reversion with fundamental overlay** — best for Nifty 50 quality stocks.

---

## Mean Reversion in Options (Premium Selling)

The options version of mean reversion is **selling premium when IV is high.**

- When IV is elevated, options are overpriced relative to realized volatility
- Selling options (iron condor, strangle) captures the premium as IV reverts to mean
- This is why Lesson 20 strategies work: IV tends to mean-revert

**India VIX mean reversion:**
- India VIX typically ranges 12–25
- When India VIX > 22: sell strangles/iron condors
- When India VIX drops back below 16–18: close positions for profit

---

## Combining Trend Following and Mean Reversion

The best traders combine both:
- On the **daily timeframe**: follow the trend
- On the **intraday timeframe**: use mean reversion for entry timing within the trend

```
Example:
Daily: Nifty in uptrend
1-hour: Nifty pulls back 0.5%, RSI at 35, near EMA 50 support
15-min: Reversal candle forms

→ The daily trend says BUY (trend following)
→ The intraday conditions say NOW (mean reversion timing)
→ Highest probability entry
```

This multi-timeframe confluence of trend direction + mean reversion entry is what advanced traders use.

---

## Practical Exercise

Open TradingView → **HDFC Bank Daily chart** → Add RSI + Bollinger Bands.

Look back 2 years. Find periods when HDFC Bank was in a sideways range (flat 200 SMA):
1. Mark each RSI < 30 occurrence. Was there a reversal?
2. Mark each Bollinger lower band touch. Was there a reversal?
3. Measure: How far did price recover before hitting resistance?
4. Compare win rate to trend-following setups on the same chart. Which had better R:R?

---

## Programmer Angle

```python
import yfinance as yf
import pandas as pd

def backtest_mean_reversion(symbol, rsi_threshold=30, exit_rsi=50):
    """
    Simple mean reversion: Buy when RSI < threshold, sell when RSI > exit_rsi.
    Only trade when 200 SMA is flat (ranging market).
    """
    df = yf.download(symbol, period="2y", interval="1d", progress=False)
    
    # RSI
    delta = df['Close'].diff()
    gain = delta.where(delta > 0, 0).rolling(14).mean()
    loss = (-delta.where(delta < 0, 0)).rolling(14).mean()
    df['rsi'] = 100 - (100 / (1 + gain / loss))
    
    # 200 SMA slope (flat = mean reversion regime)
    df['sma200'] = df['Close'].rolling(200).mean()
    df['sma200_slope'] = df['sma200'].pct_change(20) * 100  # 20-day slope %
    
    trades = []
    in_trade = False
    entry_price = 0
    
    for i in range(200, len(df)):
        is_ranging = abs(df['sma200_slope'].iloc[i]) < 3  # SMA flat ± 3% over 20 days
        
        if not in_trade:
            if is_ranging and df['rsi'].iloc[i] < rsi_threshold:
                entry_price = df['Close'].iloc[i]
                in_trade = True
        else:
            # Exit: RSI recovers above 50 or hit stop (-5%)
            if df['rsi'].iloc[i] > exit_rsi:
                pnl_pct = (df['Close'].iloc[i] - entry_price) / entry_price * 100
                trades.append({'exit': 'target', 'pnl': pnl_pct})
                in_trade = False
            elif (df['Close'].iloc[i] - entry_price) / entry_price < -0.05:
                trades.append({'exit': 'stop', 'pnl': -5.0})
                in_trade = False
    
    if trades:
        wins = [t for t in trades if t['pnl'] > 0]
        print(f"Symbol: {symbol}")
        print(f"Trades: {len(trades)}, Win rate: {len(wins)/len(trades)*100:.1f}%")
        print(f"Avg profit: {sum(t['pnl'] for t in wins) / max(len(wins),1):.2f}%")
        print(f"Avg loss: {sum(t['pnl'] for t in trades if t['pnl']<=0) / max(len(trades)-len(wins),1):.2f}%")
    
    return trades

backtest_mean_reversion("HDFCBANK.NS")
```

---

**Previous:** [Lesson 23 — Trend Following](23-trend-following.md)
**Next:** [Lesson 25 — Options Selling for Nifty/BankNifty](25-options-selling.md)
