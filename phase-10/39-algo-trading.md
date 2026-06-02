# Lesson 39 — Algo Trading Basics

## What Algo Trading Is

Algo trading = automating your trading rules into code that places orders without manual intervention.

Your strategy becomes a program that:
1. Fetches live market data
2. Evaluates entry/exit conditions
3. Places orders via broker API
4. Manages risk (stop-loss, position sizing) automatically

**Why it matters:** Removes emotion from execution. Your strategy runs exactly as written, every time.

---

## The Indian Algo Trading Ecosystem (2025–26)

### Broker APIs Available for Retail

| Broker | API Name | Language | Free? |
|--------|---------|---------|-------|
| Zerodha | Kite Connect | Python, JS, Java | ₹2,000/month |
| Fyers | Fyers API v3 | Python | Free |
| Angel One | SmartAPI | Python | Free |
| Upstox | Upstox API v2 | Python | Free |
| 5Paisa | 5Paisa API | Python | Free |
| Groww | No public API | — | N/A |

**Groww limitation:** Groww does not offer a public API for retail algo trading (as of 2025). For serious algo trading, you'll need to open a secondary broker account (Fyers or Zerodha recommended).

**Fyers** is best for beginners: free API, good documentation, active community, supports Nifty/BankNifty F&O.

---

## Setting Up Fyers API

```bash
pip install fyers-apiv3
```

```python
from fyers_apiv3 import fyersModel

# Step 1: Authentication (OAuth2 flow)
# Generate auth_code via browser login to Fyers
# Then exchange for access_token

client_id = "YOUR_APP_ID"
secret_key = "YOUR_SECRET_KEY"

# The access_token must be refreshed daily (valid for 1 trading day)
access_token = "YOUR_CLIENT_ID:YOUR_ACCESS_TOKEN"

fyers = fyersModel.FyersModel(
    client_id=client_id,
    is_async=False,
    token=access_token,
    log_path=""
)

# Fetch profile
print(fyers.get_profile())
```

---

## Fetching Live Market Data

```python
def get_live_quote(symbol="NSE:NIFTY50-INDEX"):
    """
    Fyers symbol format:
    NSE:NIFTY50-INDEX   (Nifty 50 index)
    NSE:BANKNIFTY-INDEX (Bank Nifty index)
    NSE:NIFTYBANK25JULCE48000 (BankNifty 48000 Call, July expiry)
    NSE:RELIANCE-EQ     (Reliance equity)
    """
    data = {"symbols": symbol}
    response = fyers.quotes(data=data)
    quote = response['d'][0]['v']
    return {
        'ltp': quote['lp'],      # last traded price
        'open': quote['open_price'],
        'high': quote['high_price'],
        'low': quote['low_price'],
        'volume': quote['volume'],
        'change_pct': quote['ch'],
    }

def get_historical_data(symbol, resolution="15", days=30):
    """
    resolution: "1", "2", "3", "5", "10", "15", "30", "60", "120", "240", "1D"
    """
    import time
    from datetime import datetime, timedelta
    
    to_date = int(time.time())
    from_date = int((datetime.now() - timedelta(days=days)).timestamp())
    
    data = {
        "symbol": symbol,
        "resolution": resolution,
        "date_format": "1",
        "range_from": str(from_date),
        "range_to": str(to_date),
        "cont_flag": "1"
    }
    response = fyers.history(data=data)
    
    import pandas as pd
    df = pd.DataFrame(response['candles'], columns=['timestamp', 'open', 'high', 'low', 'close', 'volume'])
    df['datetime'] = pd.to_datetime(df['timestamp'], unit='s').dt.tz_localize('UTC').dt.tz_convert('Asia/Kolkata')
    return df
```

---

## Placing Orders via API

```python
def place_order(symbol, qty, side, order_type="MARKET", limit_price=0, stop_price=0):
    """
    side: "BUY" or "SELL"
    order_type: "MARKET", "LIMIT", "STOPLOSS_MARKET", "STOPLOSS_LIMIT"
    """
    order_data = {
        "symbol": symbol,
        "qty": qty,
        "type": 2 if order_type == "MARKET" else 1,  # 1=limit, 2=market, 3=SL, 4=SL-M
        "side": 1 if side == "BUY" else -1,
        "productType": "INTRADAY",  # or "CNC" for delivery
        "limitPrice": limit_price,
        "stopPrice": stop_price,
        "validity": "DAY",
        "disclosedQty": 0,
        "offlineOrder": False,
        "orderTag": "algo_v1"
    }
    response = fyers.place_order(data=order_data)
    return response

# Example: Buy 1 lot BankNifty futures
# place_order("NSE:BANKNIFTY25JULFUT", qty=15, side="BUY")
```

---

## Simple Algo Framework

```python
import time
import schedule
import pandas as pd

class AlgoTrader:
    def __init__(self, fyers_client, symbol, capital=100000, risk_pct=0.01):
        self.fyers = fyers_client
        self.symbol = symbol
        self.capital = capital
        self.risk_pct = risk_pct
        self.position = None
    
    def get_signal(self):
        """Your strategy logic here — returns 'buy', 'sell', or None"""
        df = get_historical_data(self.symbol, resolution="15", days=5)
        
        # Simple EMA cross
        df['ema9'] = df['close'].ewm(span=9).mean()
        df['ema21'] = df['close'].ewm(span=21).mean()
        
        prev = df.iloc[-2]
        curr = df.iloc[-1]
        
        if prev['ema9'] <= prev['ema21'] and curr['ema9'] > curr['ema21']:
            return 'buy', curr['close'] - 2*curr['close']*0.005  # stop = 0.5% below
        elif prev['ema9'] >= prev['ema21'] and curr['ema9'] < curr['ema21']:
            return 'sell', None
        
        return None, None
    
    def run_once(self):
        """Called every N minutes during market hours"""
        from datetime import datetime
        now = datetime.now()
        
        # Only run during market hours
        if not (9 <= now.hour < 15 or (now.hour == 15 and now.minute <= 25)):
            return
        
        signal, stop = self.get_signal()
        
        if signal == 'buy' and self.position is None:
            # Calculate position size
            entry = get_live_quote(self.symbol)['ltp']
            risk_per_unit = entry - stop
            qty = int((self.capital * self.risk_pct) / risk_per_unit)
            
            if qty > 0:
                place_order(self.symbol, qty, "BUY")
                self.position = {'qty': qty, 'entry': entry, 'stop': stop}
                print(f"BOUGHT {qty} @ ₹{entry}, stop @ ₹{stop:.2f}")
        
        elif signal == 'sell' and self.position is not None:
            place_order(self.symbol, self.position['qty'], "SELL")
            print(f"SOLD {self.position['qty']} units")
            self.position = None

# Run every 15 minutes
trader = AlgoTrader(fyers, "NSE:NIFTY50-INDEX")
schedule.every(15).minutes.do(trader.run_once)
while True:
    schedule.run_pending()
    time.sleep(1)
```

---

## SEBI Regulations on Algo Trading (India 2025)

SEBI has been tightening algo trading rules for retail:
- **SEBI Circular (2023):** Any systematic API-based order flow must be routed through broker-approved algo infrastructure
- White-label algo platforms (Streak, Tradetron) are SEBI-compliant
- DIY API trading for personal use exists in a grey area — brokers generally allow it for personal strategies but not for providing the service to others
- Keep your strategy personal, not a commercial service

**Platforms for SEBI-compliant no-code algos:**
- **Streak** (streak.tech) — integrates with multiple brokers, visual strategy builder
- **Tradetron** (tradetron.tech) — similar, good for options strategies
- **Fyers Algo** — Fyers' own platform

---

## Practical Exercise

1. Open a Fyers account (free) — fyers.in
2. Create an app in Fyers developer portal — myapi.fyers.in
3. `pip install fyers-apiv3`
4. Complete the OAuth authentication flow (following Fyers documentation)
5. Fetch live quote for Nifty: `get_live_quote("NSE:NIFTY50-INDEX")`
6. Fetch 15-min historical data for BankNifty
7. Calculate EMA 9 and EMA 21 on the data
8. Print whether the current signal is buy/sell/neutral

Do NOT place real orders yet. Just connect and read data.

---

**Previous:** [Lesson 38 — Going Live](../phase-9/38-going-live.md)
**Next:** [Lesson 40 — Smart Money Concepts](40-smart-money-concepts.md)
