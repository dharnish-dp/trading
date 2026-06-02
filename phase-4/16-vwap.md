# Lesson 16 — VWAP

## What VWAP Is

VWAP (Volume Weighted Average Price) is the **average price paid for all shares traded during the day**, weighted by volume. It resets to zero each trading day at 9:15 IST.

```
VWAP = Σ(Typical Price × Volume for each trade) / Σ(Volume)
Typical Price = (High + Low + Close) / 3
```

VWAP represents the **true average price** at which the market has transacted. It is the benchmark against which institutional performance is measured — institutions try to execute their large orders near VWAP to minimize market impact.

---

## Why VWAP Matters

**Institutions use VWAP as their benchmark.**
- If a mutual fund buys Nifty futures at 22,000 and VWAP was 22,100 → they overpaid (bad execution)
- If they bought at 21,900 and VWAP was 22,100 → they got a good price (outperformed benchmark)

Because institutions trade relative to VWAP, it creates predictable price behavior around it:
- Price below VWAP → institutions who must buy look to buy closer to VWAP → price tends to rise
- Price above VWAP → institutions who must sell look to sell near VWAP → price tends to fall

---

## VWAP as Intraday Support/Resistance

### Price Above VWAP
- Buyers in control
- Intraday trend is bullish
- Pullbacks to VWAP = buying opportunities
- Institutions who are behind VWAP are chasing to buy → support at VWAP

### Price Below VWAP
- Sellers in control
- Intraday trend is bearish
- Rallies to VWAP = selling opportunities
- Institutions who are behind VWAP are chasing to sell → resistance at VWAP

---

## VWAP Standard Deviation Bands

Just like Bollinger Bands, VWAP has standard deviation bands:

```
VWAP + 1σ  = upper boundary of "normal" range
VWAP       = fair value
VWAP - 1σ  = lower boundary of "normal" range
VWAP ± 2σ  = extreme levels (overbought/oversold intraday)
```

**Trading the bands:**
- Price at VWAP + 2σ = statistically expensive intraday. If also at chart resistance → short opportunity.
- Price at VWAP - 2σ = statistically cheap intraday. If also at chart support → long opportunity.
- Mean reversion target: VWAP itself.

---

## VWAP Strategies

### Strategy 1: VWAP Bounce (Trend Following)
Setup:
1. Identify intraday trend direction (gap direction + first 30min candle direction)
2. If trend is up and price is above VWAP
3. Wait for price to pull back and touch VWAP
4. Look for reversal candle at VWAP (hammer, bullish engulfing)
5. Enter on candle close
6. Stop: below VWAP by 0.1–0.2% (or below the reversal candle's low)
7. Target: Intraday high, PDH, or VWAP + 2σ

### Strategy 2: VWAP Rejection (Counter-Trend)
Setup:
1. Price is below VWAP (bearish intraday)
2. Price rallies up to VWAP from below
3. Shows rejection (shooting star, bearish engulfing) at VWAP
4. Enter short on candle close
5. Stop: above VWAP by 0.1%
6. Target: Intraday low, PDL, or VWAP - 2σ

### Strategy 3: VWAP Reclaim
Most powerful. Price was below VWAP (bearish), then reclaims it with conviction.

```
9:15–10:30: Price below VWAP (bears in control)
10:30–10:45: Price surges above VWAP on high volume
10:45–11:00: Price pulls back to test VWAP from above (retest)
→ ENTRY: Buy on retest, VWAP now acting as support
→ STOP: Below the VWAP retest low
→ TARGET: PDH or range target
```

---

## Multi-Day VWAP (Anchored VWAP)

Standard VWAP resets daily. Anchored VWAP lets you start VWAP calculation from any date.

**Useful anchored VWAP starting points:**
- Start of week
- Start of month
- Start of a major move
- Post-results announcement
- Post-gap day

Anchored VWAP shows the average cost basis of all traders who entered since that point.

On TradingView: Right-click on a price/candle → Add Anchored VWAP.

---

## VWAP on Groww

Groww's stock/F&O charting has limited indicator support. VWAP is not available on Groww's chart.

**Workaround:** Use TradingView (free) side-by-side with Groww for order placement. This is what most professional Indian traders do.

1. TradingView tab: Analysis (charts, VWAP, indicators)
2. Groww tab: Order placement

---

## VWAP in Options Context

VWAP of the underlying (Nifty/BankNifty) affects option premium movement:
- Nifty above its VWAP → calls holding premium, puts losing → favor call buying or put selling
- Nifty below its VWAP → puts holding premium, calls losing → favor put buying or call selling

---

## Practical Exercise

Open TradingView → **BankNifty 5-minute chart** → Add VWAP.

Look at today's or yesterday's full session (9:15–15:30):

1. At what point did VWAP first act as support? At what point as resistance?
2. Count how many times price touched VWAP and bounced. Was each bounce tradeable?
3. Did price stay above or below VWAP for most of the day? What was the overall trend?
4. Find the VWAP reclaim moment (if it happened) — what did price do after?

---

## Programmer Angle

```python
import yfinance as yf
import pandas as pd

def calculate_vwap_with_bands(symbol, date=None, std_multiplier=2):
    """
    Calculate intraday VWAP with SD bands.
    Resets daily.
    """
    # Download 5-min data for today
    df = yf.download(symbol, period="2d", interval="5m", progress=False)
    
    # Filter to today only
    if date:
        df = df[df.index.date == pd.Timestamp(date).date()]
    else:
        today = df.index[-1].date()
        df = df[df.index.date == today]
    
    if df.empty:
        return None
    
    # Calculate typical price
    df['tp'] = (df['High'] + df['Low'] + df['Close']) / 3
    
    # Cumulative sums for VWAP
    df['tp_vol'] = df['tp'] * df['Volume']
    df['cum_tp_vol'] = df['tp_vol'].cumsum()
    df['cum_vol'] = df['Volume'].cumsum()
    df['vwap'] = df['cum_tp_vol'] / df['cum_vol']
    
    # Standard deviation bands
    df['sq_diff'] = (df['tp'] - df['vwap']) ** 2
    df['variance'] = (df['sq_diff'] * df['Volume']).cumsum() / df['cum_vol']
    df['std'] = df['variance'] ** 0.5
    df['vwap_upper'] = df['vwap'] + std_multiplier * df['std']
    df['vwap_lower'] = df['vwap'] - std_multiplier * df['std']
    
    latest = df.iloc[-1]
    print(f"Current Price: {latest['Close']:.2f}")
    print(f"VWAP: {latest['vwap']:.2f}")
    print(f"VWAP +2σ: {latest['vwap_upper']:.2f}")
    print(f"VWAP -2σ: {latest['vwap_lower']:.2f}")
    print(f"Position vs VWAP: {'ABOVE' if latest['Close'] > latest['vwap'] else 'BELOW'}")
    
    return df[['Close', 'vwap', 'vwap_upper', 'vwap_lower']]

result = calculate_vwap_with_bands("^NSEBANK")
```

---

**Previous:** [Lesson 15 — Bollinger Bands & ATR](15-bollinger-atr.md)
**Next:** [Lesson 17 — Options Basics](../phase-5/17-options-basics.md)
