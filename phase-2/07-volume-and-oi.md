# Lesson 07 — Volume Analysis & Open Interest

## What Volume Tells You

Volume = number of shares/contracts traded in a period.

Price alone tells you direction. Volume tells you **conviction**. A move on high volume is backed by institutional participation. A move on low volume is weak and may reverse.

**The core principle:**
```
High volume + price move in direction = conviction, likely to continue
Low volume + price move = weak, likely to fade
High volume + price NOT moving = absorption (supply/demand battle at that level)
```

---

## Volume Basics

### How to Read Volume Bars
```
Price chart above:
  ↗↗↗↗↗

Volume bars below:
  ████ ████ ████ ████  ← tall bars = high volume = conviction
   ██   ██              ← short bars = low volume = weak
```

- Green volume bar = buy volume dominated in that period
- Red volume bar = sell volume dominated
- Bar height = absolute number of shares traded

### Average Volume
Always compare current volume to average volume (typically 20-period average).

```
Volume ratio = Current volume / 20-period average volume
> 2.0 = exceptional volume (significant move)
1.5–2.0 = elevated (noteworthy)
0.8–1.5 = normal
< 0.8 = below average (weak participation)
```

On TradingView: Add "Volume" indicator → it automatically colors bars red/green.

---

## Volume + Price Relationships (The 4 Combinations)

### 1. Rising Price + Rising Volume = Strong Uptrend
Healthy, sustainable. Institutions are buying. Follow the trend.

### 2. Rising Price + Falling Volume = Weak Rally
Buyers are losing conviction. This rally may not sustain. Be cautious about new longs.

### 3. Falling Price + Rising Volume = Strong Downtrend / Capitulation
If during a downtrend: strong selling pressure, likely to continue.
If after a long downtrend: **climactic selling** (everyone who wants to sell has sold) = potential bottom.

### 4. Falling Price + Falling Volume = Weak Pullback
In an uptrend, this is healthy. Price pulls back but sellers have no conviction. Buyers are just waiting — good buying opportunity.

```python
# Decision matrix (programmer framing):
def interpret_volume_price(price_direction, volume_trend):
    matrix = {
        ("up", "up"):     "strong_bull — continue long",
        ("up", "down"):   "weak_rally — cautious, potential reversal",
        ("down", "up"):   "strong_sell — avoid long / potential capitulation bottom",
        ("down", "down"): "weak_pullback — buying opportunity in uptrend",
    }
    return matrix.get((price_direction, volume_trend), "undefined")
```

---

## Volume at Key Levels

### Breakout Volume
When price breaks a key S/R level, volume **must** be elevated (1.5x+ average). Without volume:
- The breakout is suspicious
- Likely a fakeout (institutions not participating)
- Wait and see, don't chase

### Reversal Volume
Reversal candles (hammer, engulfing) need high volume to be significant. A hammer with 3x average volume at support = very strong signal. Same hammer with 0.5x volume = ignore.

### Volume Shelf / Support
When a price level has high-volume activity in the past, it acts as strong support/resistance. Why? Traders who entered at that level have strong memory and will act again.

---

## On-Balance Volume (OBV)

OBV = cumulative sum of volume, adding on up days, subtracting on down days.

```
OBV today = OBV yesterday + (today's volume if price up, or -today's volume if price down)
```

**How to use OBV:**
- OBV trending up with price = healthy, confirms trend
- OBV diverging from price = warning signal

**Bullish divergence:** Price makes lower low, OBV makes higher low → selling is decreasing, buyers are accumulating quietly.

**Bearish divergence:** Price makes higher high, OBV makes lower high → despite price rising, volume is declining = weak rally.

On TradingView: Search "OBV" in indicators.

---

## Volume Profile (Advanced)

Volume Profile shows how much volume was traded **at each price level**, not over time.

```
Price Level │ Volume (horizontal bars)
─────────────────────────────────
₹500        │ ████████████████████  ← Point of Control (highest volume)
₹490        │ ██████████
₹480        │ █████
₹470        │ ██
₹460        │ ████████████
```

**Point of Control (POC):** Price level with most trading activity. Acts as a magnet — price tends to return to it.

**Value Area:** The price range containing 70% of total volume. Prices outside value area tend to return inside (mean reversion).

On TradingView: "Volume Profile Fixed Range" or "Volume Profile Visible Range" — free tier has limited access, Groww doesn't show this.

---

## Open Interest (OI) — F&O Specific

**OI applies only to futures and options, not to stocks.**

Open Interest = total number of outstanding (open) contracts that have not been settled.

```
If I buy 1 Nifty futures contract and you sell 1 → OI increases by 1
If I later sell that contract and you buy it back → OI decreases by 1
OI = contracts created and not yet closed
```

**Why OI matters:** It tells you how much money is committed to the market. High OI = many participants with positions = more conviction in the move.

---

## OI + Price: The 4 Combinations

| Price | OI | Interpretation |
|-------|-----|---------------|
| Rising | Rising | **Long buildup** — fresh buying. Bullish. |
| Rising | Falling | **Short covering** — existing shorts buying back. Less conviction than long buildup. |
| Falling | Rising | **Short buildup** — fresh selling. Bearish. |
| Falling | Falling | **Long unwinding** — existing longs selling. Less conviction than short buildup. |

**Most powerful signals:** Long buildup (up price + up OI) and Short buildup (down price + up OI).
**Weak signals:** Short covering and long unwinding — they're position closures, not new conviction.

---

## How to Check OI on NSE India

1. Go to nseindia.com
2. Market Data → Derivatives → Open Interest Spurts / OI Data
3. Or: nseindia.com/option-chain for Nifty/BankNifty option chain OI

**On Groww:** Go to F&O section → Option Chain → you can see OI for each strike. However, NSE website has better historical OI data.

**On TradingView:** Search "BANKNIFTY" → Futures chart → Add "Open Interest" indicator.

---

## OI in Option Chain: What to Watch

The option chain shows OI for all strikes. Look at:

### Max Pain
The price at which the maximum number of options expire worthless. Calculated by:
```
Max Pain = Strike where total option sellers (puts + calls) have minimum loss
```
Market makers want price to close at or near max pain on expiry. Price gravitates toward max pain, especially in the last 2–3 days before expiry. Not a perfect predictor but statistically relevant.

### PCR (Put-Call Ratio)
```
PCR = Total Put OI / Total Call OI

PCR > 1.2: Contrarian bullish signal (too many puts = too many bears = usually wrong)
PCR < 0.7: Contrarian bearish signal (too many calls = too many bulls)
PCR 0.8–1.2: Neutral
```

PCR is a sentiment indicator. It works contrarily — when everyone is bearish (high PCR), markets tend to go up (shorts get squeezed).

---

## Practical Exercise

**Part 1 — Volume on charts:**
Open NIFTY on TradingView, Daily timeframe.
1. Add Volume indicator
2. Add 20-period Volume MA (moving average)
3. Find 3 major moves (up or down). Check: was volume above average? By how much?
4. Find the last breakout of a key level. What was the volume like?

**Part 2 — OI on NSE:**
Go to nseindia.com → Option Chain → Nifty
1. Note the current OI at the ATM (at-the-money) strike — the nearest strike to current price
2. Look at strikes with highest OI — these are key levels the market is watching
3. Note which side (call or put) has more OI at those levels
4. Calculate today's PCR

---

## Programmer Angle

```python
# Fetch NSE option chain data
import requests
import pandas as pd
import json

def get_nse_option_chain(symbol="NIFTY"):
    """Fetch NSE option chain (requires session setup)"""
    
    session = requests.Session()
    
    # First hit NSE homepage to get cookies
    headers = {
        'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
        'accept-language': 'en,gu;q=0.9,hi;q=0.8',
        'accept-encoding': 'gzip, deflate, br',
    }
    
    session.get("https://www.nseindia.com", headers=headers, timeout=10)
    
    # Now fetch option chain
    url = f"https://www.nseindia.com/api/option-chain-indices?symbol={symbol}"
    response = session.get(url, headers=headers, timeout=10)
    data = response.json()
    
    records = data['records']['data']
    rows = []
    for record in records:
        ce = record.get('CE', {})
        pe = record.get('PE', {})
        rows.append({
            'strike': record['strikePrice'],
            'ce_oi': ce.get('openInterest', 0),
            'ce_volume': ce.get('totalTradedVolume', 0),
            'pe_oi': pe.get('openInterest', 0),
            'pe_volume': pe.get('totalTradedVolume', 0),
        })
    
    df = pd.DataFrame(rows)
    
    # Calculate PCR
    total_ce_oi = df['ce_oi'].sum()
    total_pe_oi = df['pe_oi'].sum()
    pcr = total_pe_oi / total_ce_oi if total_ce_oi > 0 else 0
    
    print(f"PCR: {pcr:.2f}")
    print(f"Strikes with highest OI:")
    print(df.nlargest(5, 'ce_oi')[['strike', 'ce_oi']].rename(columns={'ce_oi': 'call_oi'}))
    print(df.nlargest(5, 'pe_oi')[['strike', 'pe_oi']].rename(columns={'pe_oi': 'put_oi'}))
    
    return df

# Note: NSE may block scraping. Use during market hours and respectfully.
```

---

**Previous:** [Lesson 06 — Trend Structure](06-trend-structure.md)
**Next:** [Lesson 08 — Moving Averages](08-moving-averages.md)
