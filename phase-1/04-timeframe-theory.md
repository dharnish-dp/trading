# Lesson 04 — Timeframe Theory

## Why Timeframes Matter More Than Most Traders Think

The biggest mistake beginners make: they look at one timeframe and trade from it. Professionals use at least two, usually three timeframes simultaneously. The reason: every timeframe tells a different part of the same story.

**The fundamental rule:**
> Higher timeframe = trend direction (the "why")
> Lower timeframe = entry timing (the "when")

---

## The Timeframe Hierarchy

```
Monthly   → Macro trend (months to years)
Weekly    → Intermediate trend (weeks)
Daily     → Swing trader's primary frame
4-Hour    → Intraday bias for day traders
1-Hour    → Entry refinement
15-Min    → Precise entry timing
5-Min     → Scalping execution
1-Min     → Noise (mostly)
```

Each timeframe is a zoom level. You wouldn't navigate a city using only a country map, nor using only a street-level map. You need both.

---

## The Top-Down Analysis Framework

**Step 1 — Weekly chart:** What is the major trend? Where are the key levels?
**Step 2 — Daily chart:** What is the intermediate trend? Are we near a daily S/R level?
**Step 3 — 1-hour/15-min chart:** What is the short-term setup? Where is the entry trigger?

```
Weekly says: "Nifty is in an uptrend, currently pulling back to weekly support"
Daily says: "Price formed a hammer at daily support yesterday"
15-min says: "Price is breaking above today's high — entry trigger fires"
```

All three aligned = high probability trade. Trading against any one = reduced probability.

---

## Choosing Your Primary Timeframe

Your primary timeframe depends on your trading style:

| Trading Style | Holding Period | Primary TF | Entry TF |
|--------------|---------------|-----------|---------|
| Scalping | Seconds to minutes | 5-min | 1-min |
| Intraday | Minutes to hours (close same day) | 15-min | 5-min |
| Swing | Days to weeks | Daily | 1-hour |
| Positional | Weeks to months | Weekly | Daily |
| Investor | Months to years | Monthly | Weekly |

**For Indian beginners, start with Swing trading.** Intraday requires intense screen time and fast decisions. Swing trading on daily charts gives you time to think, learn, and react without stress.

---

## Timeframe Relationships

A general rule: **higher timeframe = 4–6x lower timeframe.**

```
4 × 15-min = 1-hour
4 × 1-hour = 4-hour (roughly)
6 × 4-hour = Daily (approximately)
5 × Daily = Weekly (5 trading days)
4 × Weekly = Monthly
```

What this means: one candle on the daily chart contains 26 five-minute candles. A breakout on the 5-min chart is tiny noise on the daily chart. Context matters.

---

## Multi-Timeframe Analysis in Practice

### Example: BankNifty Intraday Trade

```
Step 1 — Daily chart (bias):
  - BankNifty trending up
  - Price pulled back to 20 EMA
  - Daily candle yesterday: hammer at support
  → Bias: BULLISH for today

Step 2 — 1-hour chart (structure):
  - On 1-hour: higher highs and higher lows intact
  - Price currently near yesterday's high (intraday resistance)
  → Wait for break of yesterday's high before buying

Step 3 — 15-min chart (entry):
  - At 10:30, price breaks above yesterday's high
  - Volume increases on breakout candle
  - 15-min candle closes above resistance
  → ENTRY: Buy at close of breakout candle
  → STOP: Below the 15-min breakout candle's low
  → TARGET: Measured from daily pattern / next daily resistance
```

---

## Trend Alignment Concept

Trade only when multiple timeframes agree on direction. This is called **trend alignment** or **confluence**.

```python
# Conceptual model (programmer framing):
confidence_score = 0

if weekly_trend == "up":   confidence_score += 3
if daily_trend == "up":    confidence_score += 2
if hourly_trend == "up":   confidence_score += 1

# confidence_score >= 5: high probability long
# confidence_score == 3-4: medium probability
# confidence_score < 3: don't trade or trade cautiously
```

The higher the confluence, the better the setup. Don't force trades when timeframes conflict.

---

## Timeframe Conflict: What It Means

```
Situation: Weekly bullish, Daily bearish
→ Daily is in a PULLBACK within a bigger uptrend
→ Don't short (you're trading against weekly)
→ Wait for daily to stop declining, then buy
```

```
Situation: Daily bullish, hourly bearish
→ Hourly is a PULLBACK opportunity
→ Wait for hourly to stabilize, then buy on the hourly
→ This is called "buying the dip in an uptrend"
```

Conflict doesn't mean "no trade" — it means understand which direction you're trading and why.

---

## NSE India Market-Specific Timeframe Notes

### The 09:15–09:30 Zone
First 15 minutes of the Indian market are the most volatile. Large institutional orders hit, gap fills happen, and price discovery occurs. 

**Rule:** Don't trade in the first 15 minutes unless you have a very specific strategy for it. Let price settle and establish a range. This range (9:15–9:30 high and low) becomes your reference for the day.

### The 10:00–11:30 Zone  
Best quality intraday setups form here. Price has stabilized, direction is becoming clearer, institutional activity continues but is more orderly.

### The 11:30–14:00 Zone
Often slow, choppy sideways movement ("dead zone"). Many experienced traders don't trade this period.

### The 14:00–15:00 Zone
European markets open, activity picks up again. Second-best quality window.

### The 15:00–15:30 Zone
Closing bell rush. Positions being squared off, reversals common, choppy again.

---

## SGX Nifty / Gift Nifty (Pre-market Indicator)

**Gift Nifty** (formerly SGX Nifty) trades in Singapore and gives a preview of where Indian markets will open.

- Trades from ~07:30 IST
- Visible on TradingView: search "GIFTNIFTY"
- If Gift Nifty is +100 points at 9:00 IST → expect Nifty to gap up ~100 points at open
- Used by professional traders to set pre-market bias

**Important:** Gift Nifty can reverse. It's a guide, not a guarantee.

---

## Choosing Your Timeframe as a Beginner

**Phase 1 recommendation:** Start with **Daily charts for analysis, 1-hour for entry.**

Why:
- Daily charts filter out noise
- You don't need to stare at the screen all day
- Patterns on daily are more reliable
- You have time to think before entering
- You learn the concepts without the panic of fast-moving intraday

Graduate to intraday once you have:
- 50+ swing trades completed and journaled
- A positive expectancy in your journal data
- Consistent risk management

---

## Practical Exercise

Open TradingView → Load RELIANCE or HDFC BANK.

1. Start with the **Weekly** chart. Draw the current trend direction (up/down/sideways). Mark key weekly levels.
2. Drop to **Daily**. What is the daily trend? Does it align with weekly?
3. Drop to **1-hour**. Mark the current structure. Higher highs/lows or lower highs/lows?
4. Look for a 15-min setup that aligns with daily + weekly direction.

Write down what each timeframe tells you. Practice this every day for 2 weeks before placing any trades.

---

## Programmer Angle

```python
import yfinance as yf

def get_multi_tf_trend(symbol):
    """Returns trend direction for each timeframe"""
    result = {}
    
    timeframes = {
        "weekly": ("1wk", 52),   # 1 year of weekly data
        "daily": ("1d", 60),     # 60 days
        "hourly": ("1h", 30),    # 30 days of hourly
    }
    
    for tf_name, (interval, periods) in timeframes.items():
        df = yf.download(symbol, period=f"{periods}d", interval=interval, progress=False)
        if len(df) < 10:
            continue
        
        # Simple trend: is 20-period EMA above or below 50-period EMA?
        ema20 = df['Close'].ewm(span=20).mean().iloc[-1]
        ema50 = df['Close'].ewm(span=50).mean().iloc[-1]
        
        result[tf_name] = "bullish" if ema20 > ema50 else "bearish"
    
    return result

print(get_multi_tf_trend("^NSEI"))  # Nifty 50
```

---

**Previous:** [Lesson 03 — Chart Patterns](03-chart-patterns.md)
**Next:** [Lesson 05 — Support & Resistance](../phase-2/05-support-resistance.md)
