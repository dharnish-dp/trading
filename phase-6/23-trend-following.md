# Lesson 23 — Trend-Following Setups

## The Core Premise

Trend following is statistically the most proven approach to markets over the long term. The idea is simple: **the strongest predictor of tomorrow's price is today's direction.** Trends persist more than they reverse. Buying strength and selling weakness sounds counterintuitive but is more profitable than picking tops and bottoms.

---

## The Trend-Following Mindset

```
Wrong mindset: "Price has gone up 5 days in a row, it must come down soon."
Right mindset: "Price has gone up 5 days in a row, the trend is up, wait for pullback to buy."

Wrong mindset: "I missed the initial move, too late to buy."
Right mindset: "The first leg of a trend is always followed by more legs. Wait for the next entry."
```

---

## Setup 1: Pullback to EMA (Daily Swing Trade)

The most reliable swing trade setup in trending markets.

### Rules
1. **Trend confirmation:** Price above 200 SMA, EMA 20 above EMA 50, both sloping up
2. **Instrument:** Any Nifty 50 stock or the Nifty index itself
3. **Entry trigger:** Price pulls back to EMA 21 or EMA 50
4. **Confirmation candle:** Bullish reversal candle at the EMA (hammer, engulfing)
5. **Entry:** Buy on close of confirmation candle
6. **Stop:** Below the low of the confirmation candle (must be below the EMA)
7. **Target:** Previous swing high, or 2× the stop distance (1:2 R:R minimum)

```
EMA 21 pullback example (daily):
 ↗↗ (strong move up)
  ↘ (pullback toward EMA 21)
   * ← hammer at EMA 21  → ENTRY HERE
  ↗↗ (resumes uptrend)
```

### Quality Filters
- Volume on the pullback candles should be **lower** than the impulse candles (weak selling = healthy pullback)
- The pullback should not violate a key horizontal support level (if it does, the trend may be ending)
- RSI on daily should be above 40 (trend is intact)

---

## Setup 2: Breakout from Consolidation (Daily/Weekly)

After a strong trend move, price consolidates in a tight range. When it breaks out, the trend resumes.

### Pattern Variants
- Flat-top breakout (price consolidates just below resistance, breaks above)
- Triangle breakout (narrowing consolidation, breaks in trend direction)
- Cup and handle breakout

### Rules
1. **Trend must exist** before the consolidation
2. **Consolidation:** 5–30 days of tight range (no more than 5% range ideally)
3. **Breakout candle:** Closes above the consolidation high with volume 1.5× average
4. **Entry:** Buy on close of breakout candle or on retest of breakout level
5. **Stop:** Below the bottom of consolidation
6. **Target:** Height of prior trend leg, or 2× consolidation height

### The Retest Entry (Better R:R)
Often price breaks out, then pulls back to the breakout level (now support). This retest gives a better entry price than chasing the breakout.

```
────────────── ← breakout level (becomes support)
   consolidation
────────────── 

Price breaks above → you enter
OR
Price breaks above → pulls back to breakout level → holds → you enter here (retest)
Better R:R because stop is tighter (just below breakout level)
```

---

## Setup 3: Moving Average Cross with Trend Filter (Intraday)

For intraday on 15-min charts.

### Rules
1. Daily chart must show uptrend (above 200 SMA)
2. On 15-min chart, add EMA 9 and EMA 21
3. When EMA 9 crosses above EMA 21 → entry signal
4. Price must also be above VWAP at time of cross
5. Volume must be above average
6. Enter on candle that crosses
7. Stop: below EMA 21 or below the cross candle's low
8. Trail stop using EMA 9 (exit when price closes below EMA 9)

---

## Setup 4: Higher High Breakout (Strong Trending Stocks)

Simple and powerful for stocks in strong uptrends.

### Rules
1. Stock is in clear uptrend (HH + HL structure)
2. Each new swing high is your trigger
3. When current price breaks above previous swing high → entry
4. Stop: below previous swing low (last HL)
5. Target: Measured move (prior swing high to prior swing low height, added from breakout)

This is how growth stocks trend — they make new highs repeatedly. Each new high is a valid entry.

---

## Trend Following with Options

Instead of buying stocks, use options to trend-follow with leverage and defined risk.

### Approach
1. Identify stock/index in strong uptrend
2. Buy ATM or slightly OTM call
3. Use 2–4 week expiry (don't use weekly — theta too high)
4. Your stop in the option: exit if underlying breaks key support
5. Your target: next resistance level

**Key rule:** Buy options when trend is established, not at the very beginning. Let the trend prove itself first.

---

## Trend Following Stocks to Watch (India 2025–26 Context)

Look for stocks with these characteristics:
- 52-week high recently broken (breakout from long base)
- Strong EPS growth for 3+ consecutive quarters
- FII/DII net buyers over past 3 months
- Price above 200 DMA with 200 DMA sloping up

**Screeners:** Screener.in → Create filter: `Price > MA200 and MA50 > MA200 and EPS growth > 20%`

---

## Common Mistakes in Trend Following

1. **Selling too early** — taking 1:1 R:R in a strong trend. The big profits come from riding trends with trailing stops.
2. **Buying after 5 consecutive up days without a pullback** — overextended, poor R:R
3. **Holding through obvious reversal signals** — when a trend breaks structure (BOS), exit. Don't hold hoping for recovery.
4. **Trend following in low-volatility/ranging market** — all the setups fail. First confirm the market is trending.

---

## Practical Exercise

Open Screener.in. Create a filter:
```
Current Price > 200 Day Moving Average
AND 50 Day Moving Average > 200 Day Moving Average
AND Quarterly Net Profit Growth > 20%
AND Return on Equity > 15%
```

Pick 3 stocks from this list. Open their daily charts on TradingView. For each:
1. Confirm the trend structure (HH + HL)
2. Find the last pullback to EMA 21
3. Was there a valid entry? Did it work?
4. Where is the current EMA 21? Is price near it now?

---

## Programmer Angle

```python
import yfinance as yf
import pandas as pd

def find_trend_pullback_opportunities(symbols, ema_period=21):
    """Find stocks pulling back to EMA in an uptrend"""
    opportunities = []
    
    for sym in symbols:
        try:
            df = yf.download(sym, period="3mo", interval="1d", progress=False)
            
            df['ema'] = df['Close'].ewm(span=ema_period).mean()
            df['sma200'] = df['Close'].rolling(200).mean()
            df['ema50'] = df['Close'].ewm(span=50).mean()
            
            last = df.iloc[-1]
            prev = df.iloc[-2]
            
            # Trend check
            in_uptrend = (last['Close'] > last['sma200'] and 
                         last['ema50'] > last['sma200'])
            
            # Pulling back to EMA
            near_ema = abs(last['Close'] - last['ema']) / last['ema'] < 0.015  # within 1.5%
            
            # Was above EMA recently (not in a breakdown)
            was_above_ema = prev['Close'] > prev['ema']
            
            if in_uptrend and near_ema and was_above_ema:
                pct_from_ema = (last['Close'] - last['ema']) / last['ema'] * 100
                opportunities.append({
                    'symbol': sym,
                    'price': round(last['Close'], 2),
                    'ema': round(last['ema'], 2),
                    'pct_from_ema': round(pct_from_ema, 2)
                })
        
        except Exception:
            continue
    
    return sorted(opportunities, key=lambda x: abs(x['pct_from_ema']))

# Nifty 50 stocks
nifty50 = ['RELIANCE.NS', 'TCS.NS', 'HDFCBANK.NS', 'INFY.NS', 'HINDUNILVR.NS']
opps = find_trend_pullback_opportunities(nifty50)
for o in opps:
    print(f"{o['symbol']}: ₹{o['price']} | EMA21: ₹{o['ema']} | {o['pct_from_ema']:+.2f}% from EMA")
```

---

**Previous:** [Lesson 22 — VWAP Strategies](22-vwap-strategies.md)
**Next:** [Lesson 24 — Mean Reversion Setups](24-mean-reversion.md)
