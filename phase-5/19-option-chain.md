# Lesson 19 — Option Chain Reading

## What the Option Chain Is

The option chain is a table showing **all available options for a specific underlying** at all strike prices and expiry dates, with real-time data on price, OI, volume, IV, and Greeks.

It is the most important data tool for options traders. Knowing how to read it is non-negotiable.

---

## Option Chain Layout (NSE India)

Access: nseindia.com → Market Data → Option Chain

```
CALLS                                     PUTS
OI  | Chng | Vol | IV | LTP | Strike | LTP | IV | Vol | Chng | OI
─────────────────────────────────────────────────────────────────
(Blue = ITM calls and OTM puts, shown differently)
1,23,456 | +2,345 | 8,765 | 14.5% | 180 | 21900 | 35  | 12.1% | 3,456 | -456 | 65,432
2,45,678 | -1,234 | 9,876 | 13.8% | 145 | 22000 | 45  | 13.2% | 5,678 | +789 | 98,765 ← ATM
3,12,345 | +5,678 | 12,345 | 13.1% | 112 | 22050 | 58  | 13.8% | 7,890 | +1,234 | 1,23,456
...
```

### Columns Explained

| Column | What It Means |
|--------|--------------|
| OI (Call side) | Total open contracts for this call strike |
| Chng in OI | Change in OI from yesterday → fresh buildup or unwinding |
| Volume | Contracts traded today |
| IV | Implied Volatility of this specific option |
| LTP | Last traded price (premium) |
| Strike | The exercise price |
| (Same columns for Puts on right side) |

---

## What to Look For in the Option Chain

### 1. Where Is the Maximum OI?

The strike with highest call OI = **call writing wall** (sellers have lots of calls there → price will face resistance)

The strike with highest put OI = **put writing wall** (sellers have lots of puts there → price will find support)

```
Example:
Highest Call OI: 22,200 strike → resistance wall
Highest Put OI: 21,800 strike → support wall

Implication: Market likely to stay between 21,800 and 22,200 until expiry
This range is the "option pain range" for buyers, profit zone for sellers
```

**Important caveat:** Large OI can unwind quickly if the market moves strongly. Don't treat OI walls as guaranteed levels.

### 2. Change in OI (Momentum Signal)

| Call OI Change | Put OI Change | Interpretation |
|---------------|---------------|----------------|
| Increasing | Decreasing | Bearish (call writing, put covering) |
| Decreasing | Increasing | Bullish (call covering, put writing) |
| Increasing | Increasing | Neutral/range-bound expected |
| Decreasing | Decreasing | Volatile move expected (positions clearing) |

### 3. PCR (Put-Call Ratio)

```
PCR = Total Put OI / Total Call OI
```

NSE publishes PCR on the option chain page.

| PCR | Interpretation | Market Direction |
|-----|---------------|-----------------|
| > 1.3 | Too many bears → contrarian bullish | Likely up |
| 0.8–1.2 | Balanced | Neutral/sideways |
| < 0.7 | Too many bulls → contrarian bearish | Likely down |

PCR is a **sentiment contrarian indicator**. When everyone is positioned one way, the market often goes the other way to take their money.

### 4. OI at the ATM Strike

The ATM strike's OI changes in OI are real-time indicators of smart money positioning.

- ATM call OI rising sharply = fresh call writing = sellers expect market to go no higher
- ATM put OI rising sharply = fresh put writing = sellers expect market to go no lower

### 5. Implied Volatility Skew

IV is not the same across all strikes.

**Normal (right skew):** OTM puts have higher IV than OTM calls. This is normal — insurance demand on the downside.

```
Strike:  21,500  21,800  22,000  22,200  22,500
IV:        18%    15.5%   13.5%   12%    11.5%
           ↑ high              ↑ lower (call side)
```

**Inverted skew:** Calls have higher IV than puts → rare, signals panic buying / short squeeze.

**Flat skew:** All IV roughly equal → unusual, watch out for volatility expansion.

---

## Max Pain Theory

**Max Pain** = the strike price at which the maximum number of option sellers profit (buyers lose most).

Logic: Option sellers (usually smart money) profit when options expire worthless. They have an incentive (via delta hedging) to keep price near the strike where buyers lose most.

**Calculating Max Pain:**
For each strike, calculate total dollar value of options that would expire worthless if price closes there. The strike with minimum total loss for sellers (= maximum loss for buyers) = Max Pain.

```python
def calculate_max_pain(option_chain_df):
    """
    option_chain_df: DataFrame with columns:
      strike, call_oi, put_oi
    """
    max_pain_values = {}
    
    strikes = option_chain_df['strike'].tolist()
    
    for test_price in strikes:
        total_pain = 0
        
        for _, row in option_chain_df.iterrows():
            # Call pain: calls with strike below test_price expire worthless
            if row['strike'] < test_price:
                total_pain += row['call_oi'] * (test_price - row['strike'])
            
            # Put pain: puts with strike above test_price expire worthless  
            if row['strike'] > test_price:
                total_pain += row['put_oi'] * (row['strike'] - test_price)
        
        max_pain_values[test_price] = total_pain
    
    max_pain_strike = min(max_pain_values, key=max_pain_values.get)
    return max_pain_strike

# Price tends to gravitate toward max pain in the last 2-3 days before expiry
```

**Using max pain in practice:**
- In the last 2 days before expiry, max pain acts as a magnet
- If current price is far from max pain, be cautious about holding directional options
- Not 100% reliable but statistically useful — especially for weekly expiries

---

## Option Chain on Groww

Groww shows a simplified option chain:
1. F&O section → Select Nifty/BankNifty
2. Shows CE and PE premiums by strike
3. Does not show OI change, IV, or PCR as prominently as NSE website

**For serious analysis:** Use NSE India website or Sensibull alongside Groww.

**Sensibull (sensibull.com):**
- Free tier shows option chain with OI heatmap
- Shows max pain
- Shows PCR
- Visualizes OI changes over time
- Very useful for Indian options traders

---

## Intraday Option Chain Monitoring

During trading hours, watch for:

1. **OI shifting:** If large OI suddenly appears at a new strike = smart money repositioning
2. **IV spike:** If IV of one option spikes sharply = unusual activity, potential large move coming
3. **Premium collapse:** If ATM call premium collapses without price moving → vol crush, sell-off in premium
4. **OI drain near expiry:** Mass closing of positions = expected large move

---

## Practical Exercise

Visit nseindia.com → Option Chain → Select NIFTY → Current week's expiry.

1. Identify max call OI and max put OI strikes → your expected range
2. Calculate PCR (sum of all put OI / sum of all call OI)
3. Note change in OI at the ATM strike (positive or negative?)
4. Check IV at ATM vs OTM puts → is there skew?
5. Record all these values. Tomorrow, check what happened.

Do this every day for 2 weeks before trading options. You're learning to read market positioning.

---

**Previous:** [Lesson 18 — Options Greeks](18-options-greeks.md)
**Next:** [Lesson 20 — Options Strategies](20-options-strategies.md)
