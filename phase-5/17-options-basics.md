# Lesson 17 — Options Basics

## What an Option Is

An option is a **contract that gives you the right, but not the obligation, to buy or sell an underlying asset at a specified price before a specified date.**

The key word: **right**, not obligation. This asymmetry is why options behave so differently from stocks.

---

## The Two Types of Options

### Call Option (CE)
- Gives you the **right to BUY** the underlying at the strike price
- Profits when underlying price **rises**
- You are bullish

### Put Option (PE)
- Gives you the **right to SELL** the underlying at the strike price
- Profits when underlying price **falls**
- You are bearish

---

## Terminology Defined Precisely

### Underlying
The asset the option is based on. In India: Nifty 50 index, Bank Nifty index, individual stocks.

### Strike Price
The fixed price at which you have the right to buy (call) or sell (put). Nifty options trade in strikes of 50 (e.g., 22,000, 22,050, 22,100...). BankNifty in strikes of 100.

### Expiry
The date on which the contract expires. After this date, the option is worthless if not in-the-money.

**Indian market expiries:**
- **Weekly options:** Expire every Thursday (Nifty), every Wednesday (BankNifty). These are the most liquid and most traded.
- **Monthly options:** Last Thursday of each month (Nifty), last Wednesday (BankNifty).
- **Long-dated options:** Up to 3 months out (less liquid)

### Premium
The **price you pay to buy the option.** This is your total maximum loss as a buyer. Premium is quoted per unit (1 share/index unit).

```
If Nifty 22,000 Call premium = ₹150 and lot size = 25
Total cost = 150 × 25 = ₹3,750 per lot
```

### Lot Size
You cannot trade 1 unit of index options. You must trade in lots.
- Nifty lot size = 25
- BankNifty lot size = 15

### Moneyness (ITM / ATM / OTM)

```
For a Call option on Nifty at 22,000 (current Nifty = 22,100):
  OTM (Out of the Money): Strike > Current Price → 22,200 call, 22,300 call
  ATM (At the Money): Strike ≈ Current Price → 22,100 call
  ITM (In the Money): Strike < Current Price → 22,000 call, 21,900 call

For a Put option on Nifty at 22,000 (current Nifty = 22,100):
  OTM: Strike < Current Price → 21,900 put, 21,800 put
  ATM: Strike ≈ Current Price → 22,100 put
  ITM: Strike > Current Price → 22,200 put, 22,300 put
```

**ITM options are more expensive** (they already have intrinsic value).
**OTM options are cheaper** but have lower probability of profit.

---

## Option Value Components

Option Premium = Intrinsic Value + Time Value

### Intrinsic Value
How much the option is worth if exercised right now.

```
For a Call:  Intrinsic = max(0, Current Price - Strike)
For a Put:   Intrinsic = max(0, Strike - Current Price)

Example: Nifty = 22,100, Strike = 22,000 Call
Intrinsic = max(0, 22,100 - 22,000) = ₹100

OTM options have zero intrinsic value.
```

### Time Value (Extrinsic Value)
```
Time Value = Premium - Intrinsic Value
```
The extra premium above intrinsic value. Represents:
- Time remaining to expiry (more time = more time value)
- Implied volatility (more uncertainty = more time value)

**Time value decays to zero at expiry.** This is the most important characteristic of options.

---

## Option Buyer vs Option Seller

This is the most critical distinction in options trading.

### Option Buyer
- **Pays** the premium
- **Limited loss** = only the premium paid
- **Unlimited potential profit** (for calls in theory; puts limited to underlying going to zero)
- Wins if option becomes ITM by enough to cover premium paid
- **Probability disadvantage:** Most options expire worthless. Statistically, buyers lose more often than they win.

### Option Seller (Writer)
- **Receives** the premium upfront
- **Limited profit** = only the premium received
- **Theoretically unlimited loss** (for naked calls/puts — needs margin)
- Wins if option expires worthless (or loses less value than premium received)
- **Probability advantage:** Most options expire worthless. Sellers win more often.

```
Buyer:   Low probability of winning, high reward when right
Seller:  High probability of winning, limited reward, large risk when wrong
```

**The paradox:** Most professional traders in India sell options. The consistent income comes from selling. But a few large losing trades can wipe out months of profits if risk isn't managed.

---

## Settlement in India

### Cash Settlement (Index Options)
Nifty and BankNifty options are **cash settled**. You never receive/deliver the actual index. At expiry, you receive the intrinsic value in cash.

```
You bought Nifty 22,000 Call
At expiry, Nifty = 22,300
Settlement = (22,300 - 22,000) × 25 (lot size) = ₹7,500 profit per lot
```

### Physical Settlement (Stock Options)
Individual stock options are **physically settled** in India since 2019.
- ITM stock options result in actual delivery of shares
- This requires you to have the capital/shares to deliver
- Most traders square off stock option positions before expiry to avoid delivery

**Important:** Always close stock options positions before expiry if you cannot take/give delivery. Failure to do so leads to forced delivery with penalties.

---

## How to Trade Options on Groww

1. Ensure F&O segment is activated on your account
2. Go to Groww app → Explore → Options (or F&O)
3. Select instrument: NIFTY, BANKNIFTY, or a stock
4. Select expiry date (weekly/monthly)
5. Select strike price
6. Choose CE (call) or PE (put)
7. Choose Buy or Sell
8. Enter quantity (number of lots × lot size)
9. Choose order type: Market or Limit

**Groww note:** Groww's options interface is functional but basic. For more detailed option chain analysis, use NSE India website alongside Groww for execution.

---

## Margin Requirements

### Buying Options
Margin = full premium cost
```
Buy 1 lot Nifty 22,000 CE at ₹150 premium
Margin needed = 150 × 25 = ₹3,750
```
This is your maximum loss.

### Selling Options
Margin = calculated by SEBI's SPAN + Exposure margin formula. Much higher than buying.
```
Sell 1 lot Nifty 22,000 CE (approximately):
SPAN margin ≈ ₹80,000–₹1,20,000
(Varies with volatility — check Groww's margin calculator)
```

Groww shows required margin before you place the order. Always check it.

---

## Practical Exercise

Open NSE India website → nseindia.com → Option Chain → Nifty

1. Find the current Nifty spot price
2. Identify the ATM strike (nearest strike to current price)
3. Look at the ATM call and put premiums. Note them.
4. Look at the OTM strikes (2 strikes above for call, 2 below for put). What are their premiums?
5. Note the difference between ATM and OTM premium — this is time value vs intrinsic value at work
6. Check the expiry date. How many days until expiry?

On Groww: Search "NIFTY" in F&O section. Look at available options. Don't trade yet — just navigate.

---

## Programmer Angle

```python
# Black-Scholes option pricing model (the math behind option premiums)
import numpy as np
from scipy.stats import norm

def black_scholes(S, K, T, r, sigma, option_type='call'):
    """
    S = current price of underlying
    K = strike price
    T = time to expiry in years (e.g., 7 days = 7/365)
    r = risk-free rate (India: ~7% = 0.07)
    sigma = implied volatility (e.g., 15% = 0.15)
    """
    d1 = (np.log(S/K) + (r + 0.5*sigma**2)*T) / (sigma * np.sqrt(T))
    d2 = d1 - sigma * np.sqrt(T)
    
    if option_type == 'call':
        price = S * norm.cdf(d1) - K * np.exp(-r*T) * norm.cdf(d2)
    else:  # put
        price = K * np.exp(-r*T) * norm.cdf(-d2) - S * norm.cdf(-d1)
    
    return price

# Example: Nifty at 22,000, ATM call, 7 days to expiry, IV=15%
S = 22000   # Nifty spot
K = 22000   # ATM strike
T = 7/365   # 7 days
r = 0.07    # risk-free rate
sigma = 0.15  # 15% implied volatility

call_price = black_scholes(S, K, T, r, sigma, 'call')
put_price = black_scholes(S, K, T, r, sigma, 'put')

print(f"Theoretical ATM Call: ₹{call_price:.2f}")
print(f"Theoretical ATM Put: ₹{put_price:.2f}")
# These should be roughly equal for ATM (put-call parity)
```

---

**Previous:** [Lesson 16 — VWAP](../phase-4/16-vwap.md)
**Next:** [Lesson 18 — Options Greeks](18-options-greeks.md)
