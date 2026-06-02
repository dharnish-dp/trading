# Lesson 21 — Opening Range Breakout (ORB)

## What Is ORB?

The Opening Range Breakout is one of the most consistently profitable intraday strategies in Indian markets. The concept: the range formed in the first N minutes of trading becomes the reference for the rest of the day.

**Logic:** The first 15–30 minutes are the most volatile. Market is discovering price after overnight news and global cues. Once this price discovery settles, the resulting range contains important information about supply and demand for the day.

---

## The Standard ORB: 9:15–9:45 (30-minute range)

```
9:15 open → market establishes direction, major orders hit
9:15–9:45 → Opening Range (OR) forms:
  OR High (ORH) = highest price in this 30-min window
  OR Low (ORL)  = lowest price in this 30-min window
  
9:45 onward:
  Break above ORH = Bullish signal → Long entry
  Break below ORL = Bearish signal → Short entry
```

---

## ORB Setup Rules

### Entry Rules
1. Let the 9:15–9:45 range form completely (don't enter during this window)
2. After 9:45:
   - If price breaks and **closes** above ORH → enter long
   - If price breaks and **closes** below ORL → enter short
3. Entry on the candle that closes outside the range

### Stop-Loss
- Long: stop below the ORH (the breakout level itself becomes support)
- Short: stop above the ORL
- Alternatively: stop at the midpoint of the OR

### Target
- Minimum target: OR height (ORH - ORL) added from breakout point
- Extended target: 2× or 3× OR height

```
Example:
ORH = 22,150, ORL = 22,050, OR height = 100 points
Breakout above 22,150 at 10:00

Entry: 22,155 (just above ORH)
Stop: 22,050 (below ORL) → risk = 105 points
Target 1: 22,250 (1× height above ORH) → reward = 95 points
Target 2: 22,350 (2× height) → reward = 195 points
```

---

## ORB Filters (Improve Quality)

### Filter 1: Confirm with Volume
The breakout candle should have above-average volume. Low volume breakout = likely fake.

### Filter 2: Align with Gap Direction
If Nifty gaps up at open (opens above yesterday's close):
- Bullish ORB breakout aligns with gap direction = stronger signal
- Bearish ORB breakout against gap direction = weaker, be cautious

### Filter 3: VWAP Alignment
- For long ORB: VWAP should be below current price and sloping up
- For short ORB: VWAP above current price and sloping down

### Filter 4: Broader Market Alignment
- Check BankNifty direction as confirmation for Nifty trades
- Both breaking in same direction = stronger signal

### Filter 5: Avoid Small OR
If OR height < 50 points (Nifty), the breakout may not offer enough profit to cover commissions and risk. Skip or adjust targets.

---

## Variants of ORB

### 15-Minute ORB
9:15–9:30 range. More aggressive, smaller range, more false breakouts. Better for high-volatility days.

### 1-Hour ORB
9:15–10:15 range. More conservative. Larger range, higher success rate, but misses early moves.

### Previous Day High/Low Breakout (PDH/PDL)
A variant: use yesterday's high and low as the reference levels instead of today's opening range. Break above PDH = bullish. Break below PDL = bearish.

---

## ORB on BankNifty vs Nifty

BankNifty: Higher ATR, wider ORs, bigger moves but also bigger losses. Use proportionally wider stops.

Nifty: More stable, smaller ranges. Better for beginners.

For options trading with ORB:
- Wait for ORB confirmation
- Buy ATM or slightly OTM calls/puts in the direction of the breakout
- Target: 1× OR height profit in underlying = roughly 2–3× your option premium

---

## Practical Exercise

Backtest on TradingView:
1. Open BankNifty 5-minute chart
2. For the last 20 trading days, manually identify: OR High, OR Low for each day
3. Mark the breakout direction
4. Calculate: how many breakouts were profitable? What was average profit vs average loss?
5. Now apply the filters: Does VWAP alignment or volume filter improve the results?

---

## Programmer Angle

```python
import yfinance as yf
import pandas as pd

def backtest_orb(symbol="^NSEBANK", or_minutes=30, lookback_days=60):
    """Backtest Opening Range Breakout strategy"""
    
    df = yf.download(symbol, period=f"{lookback_days}d", interval="5m", progress=False)
    df.index = pd.to_datetime(df.index)
    
    results = []
    trading_days = df.index.normalize().unique()
    
    for day in trading_days:
        day_data = df[df.index.normalize() == day]
        
        if len(day_data) < 10:
            continue
        
        # Opening range: first N minutes (or_minutes/5 bars of 5-min data)
        or_bars = or_minutes // 5
        opening_range = day_data.iloc[:or_bars]
        rest_of_day = day_data.iloc[or_bars:]
        
        orh = opening_range['High'].max()
        orl = opening_range['Low'].min()
        or_height = orh - orl
        
        if or_height < 50:  # Skip small ranges
            continue
        
        # Track first breakout
        trade = None
        for _, row in rest_of_day.iterrows():
            if trade is None:
                if row['Close'] > orh:  # Bullish breakout
                    trade = {
                        'direction': 'long',
                        'entry': orh,
                        'stop': orl,
                        'target': orh + or_height,
                        'entry_time': row.name
                    }
                elif row['Close'] < orl:  # Bearish breakout
                    trade = {
                        'direction': 'short',
                        'entry': orl,
                        'stop': orh,
                        'target': orl - or_height,
                        'entry_time': row.name
                    }
            else:
                # Check exit
                if trade['direction'] == 'long':
                    if row['Low'] <= trade['stop']:
                        trade['exit'] = trade['stop']
                        trade['pnl'] = trade['stop'] - trade['entry']
                        break
                    elif row['High'] >= trade['target']:
                        trade['exit'] = trade['target']
                        trade['pnl'] = trade['target'] - trade['entry']
                        break
                else:
                    if row['High'] >= trade['stop']:
                        trade['exit'] = trade['stop']
                        trade['pnl'] = trade['entry'] - trade['stop']
                        break
                    elif row['Low'] <= trade['target']:
                        trade['exit'] = trade['target']
                        trade['pnl'] = trade['entry'] - trade['target']
                        break
        
        if trade and 'pnl' in trade:
            results.append(trade)
    
    if results:
        wins = [r for r in results if r['pnl'] > 0]
        losses = [r for r in results if r['pnl'] <= 0]
        print(f"Total trades: {len(results)}")
        print(f"Win rate: {len(wins)/len(results)*100:.1f}%")
        print(f"Avg win: {sum(r['pnl'] for r in wins)/max(len(wins),1):.1f}")
        print(f"Avg loss: {sum(r['pnl'] for r in losses)/max(len(losses),1):.1f}")
    
    return results
```

---

**Previous:** [Lesson 20 — Options Strategies](../phase-5/20-options-strategies.md)
**Next:** [Lesson 22 — VWAP Strategies](22-vwap-strategies.md)
