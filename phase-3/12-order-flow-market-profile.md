# Lesson 12 — Order Flow & Market Profile

## Order Flow: What It Is

Order flow analysis reads the actual buy and sell orders being executed in the market in real time. It's the most direct way to see institutional activity.

**Candlesticks show you the result. Order flow shows you the process.**

---

## Level 2 Data (Market Depth)

On NSE, you can see the order book — the list of pending buy and sell orders at various prices.

```
Sell Orders (Offers):
₹500.50 — 5,000 shares
₹500.30 — 12,000 shares
₹500.20 — 8,000 shares
────────────────────── ← Current Price: ₹500.10
₹500.00 — 20,000 shares
₹499.90 — 15,000 shares
₹499.50 — 7,000 shares
Buy Orders (Bids):
```

**Bid-Ask Spread:** Difference between best buy and best sell price. Tighter spread = more liquid stock.

**What order book reveals:**
- Large orders at a level = institutional presence
- Suddenly disappearing large orders (order spoofing) = manipulation, be cautious
- Thin order book = wide spreads, easy to move = volatile

On Groww: You can see depth (bid/ask) on the stock detail page. For professional depth, use Zerodha Kite or dedicated platforms.

---

## Footprint Charts (Advanced Order Flow)

Footprint charts show exactly how many contracts were traded at each price level within each candle, split by buys vs sells.

```
Each candle shows:
Sell Volume × Buy Volume at each price level

Example 15-min candle (BankNifty futures):
₹49,200: 1,200 × 800
₹49,150: 900  × 2,100  ← more buying here
₹49,100: 600  × 3,500  ← strong buying pressure
₹49,050: 2,800 × 400   ← strong selling pressure
```

This is institutional-level analysis. Available on paid platforms like Jigsaw Trading, Sierra Chart. Not available on free TradingView or Groww.

**For beginners:** Focus on Lesson 11 (Wyckoff) and volume analysis first. Footprint charts are Phase 10 territory.

---

## Market Profile

Market Profile organizes trading data differently: by price level and time, not by candle/time.

### Time Price Opportunity (TPO)
For each 30-minute period, each price level that traded is marked with a letter. The result shows a bell curve distribution.

```
Price  │ A = 9:15-9:45, B = 9:45-10:15, etc.
₹500   │ A B C D
₹499   │ A B C D E F G
₹498   │ A B C D E F G H    ← most time spent here
₹497   │ A B C D E F G H I
₹496   │ A B C D E F G
₹495   │ A B C
₹494   │ A
```

### Key Market Profile Levels

**Point of Control (POC):** Price level with most time/volume. Market's "fair value" for that day. Price tends to return to it.

**Value Area (VA):** The 70% of volume in the center of the distribution. Value Area High (VAH) and Value Area Low (VAL) are key levels.

**Profile Shapes:**
- **Normal (bell curve):** Balanced two-sided market. Institutions satisfied at current prices.
- **Trend day:** Elongated profile, price moved strongly one direction. Strong directional conviction.
- **P-shaped:** Tail at bottom, bulk at top → bullish. Short covering drove price up.
- **b-shaped:** Tail at top, bulk at bottom → bearish. Long liquidation drove price down.

---

## Using Market Profile in India

**For Nifty/BankNifty intraday:**
- Previous day's POC = key magnet level for today
- Price above yesterday's VAH = buyers in control
- Price below yesterday's VAL = sellers in control
- Price inside value area = two-sided, range-trade

**Available tools:**
- TradingView Pro/Pro+: Has Market Profile (TPO chart) — not on free tier
- Amibroker with data feed: Can build custom profile
- Sensibull: Has some profile-like analytics for options

---

## VWAP as Simplified Order Flow

VWAP (Volume Weighted Average Price) is the closest free, real-time proxy to market profile's POC.

```
VWAP = Sum(Price × Volume for each trade) / Sum(Volume for each trade)

Intraday VWAP resets to zero each day at 9:15
```

**VWAP Standard Deviation Bands:**
- VWAP ± 1 SD = 68% of volume occurs here (value area equivalent)
- VWAP ± 2 SD = extreme levels, mean reversion zone

**Usage:**
- Price above VWAP + VWAP sloping up = intraday bullish
- Price rejects VWAP from below = downtrend confirmed
- Long entry: Price drops to VWAP, shows reversal candle, buy
- Short entry: Price rallies to VWAP from below, shows rejection, sell

On TradingView: Add "VWAP" indicator (free).

---

## Delta (Volume Delta)

Delta = Buy volume - Sell volume for a period.

- Positive delta + price up = buying pressure driving price. Healthy.
- Negative delta + price up = price rising despite selling → weak rally (institutions selling into retail buying)
- Positive delta + price down = buying into a fall → potential exhaustion of sellers

**Not available on free platforms.** Requires specialized software or NSE's FII/DII data as a proxy.

**Proxy for delta in India:** Watch FII (Foreign Institutional Investor) buy/sell data, published daily by NSE. When FIIs are net sellers but price is holding or rising = DII buying = support likely.

---

## FII/DII Data (India-Specific Intelligence)

Every day, NSE publishes what FIIs (foreign funds) and DIIs (domestic funds) bought or sold.

- **FII net buyer + price up = smart money buying** → bullish
- **FII net seller + price up = retail driving** → fragile rally
- **FII net seller + price falling = institutional distribution** → avoid long
- **DII net buyer + FII selling + price holding = DII absorbing supply** → watch for reversal

Where to find: nseindia.com → Market Data → FII/DII Activity

This is free, delayed (end of day), and highly useful for swing/positional traders.

---

## Practical Exercise

**Part 1 — VWAP practice:**
Open TradingView → BankNifty → 5-minute chart → Add VWAP.

Look at today's (or yesterday's) session:
1. When price was above VWAP, did it act as support on pullbacks?
2. When price was below VWAP, did it act as resistance on bounces?
3. Find 2 clean VWAP bounce setups

**Part 2 — FII/DII analysis:**
Visit nseindia.com → Market Data → FII/DII Activity.
Check the last 10 trading days:
1. On days FIIs were net sellers, what did Nifty do?
2. On days FIIs were net buyers, what did Nifty do?
3. Find a day where FII sold but market held → DII absorbed. What happened next?

---

## Programmer Angle

```python
import requests
import pandas as pd

def get_fii_dii_data():
    """
    Fetch FII/DII activity from NSE.
    Returns a DataFrame with buy/sell values.
    """
    session = requests.Session()
    headers = {
        'user-agent': 'Mozilla/5.0',
        'accept': 'application/json',
    }
    
    # Get NSE cookies first
    session.get("https://www.nseindia.com", headers=headers)
    
    url = "https://www.nseindia.com/api/fiidiiTradeReact"
    response = session.get(url, headers=headers)
    
    if response.status_code == 200:
        data = response.json()
        df = pd.DataFrame(data)
        return df
    else:
        print(f"Failed: {response.status_code}")
        return None

def calculate_vwap(df):
    """Calculate VWAP from OHLCV data"""
    typical_price = (df['High'] + df['Low'] + df['Close']) / 3
    vwap = (typical_price * df['Volume']).cumsum() / df['Volume'].cumsum()
    return vwap

# For intraday data with volume
import yfinance as yf
intraday = yf.download("^NSEI", period="1d", interval="5m", progress=False)
intraday['VWAP'] = calculate_vwap(intraday)
print(intraday[['Close', 'VWAP']].tail(10))
```

---

**Previous:** [Lesson 11 — Wyckoff Method](11-wyckoff-method.md)
**Next:** [Lesson 13 — RSI](../phase-4/13-rsi.md)
