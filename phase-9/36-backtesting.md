# Lesson 36 — Backtesting

## What Backtesting Is

Backtesting = running your trading rules on historical data to measure performance before risking real capital.

**Why it matters:** Intuition about a strategy is unreliable. Backtesting replaces opinion with data. You find out if the strategy actually works, in what conditions, and what the realistic expectancy is.

---

## Types of Backtesting

### Manual Backtesting
You scroll through historical charts and apply your rules visually, logging each trade.

**Pros:** Builds chart-reading skill, forces understanding of each trade
**Cons:** Slow, subject to hindsight bias (you "remember" what happened)

**Best practice:** Use TradingView's bar replay feature (scroll back, replay bar by bar). This prevents seeing future bars.

### Automated Backtesting (Programmer Approach)
Write code that implements your rules and runs on historical OHLCV data.

**Pros:** Fast, objective, no hindsight bias, can test thousands of variations
**Cons:** Risk of overfitting (rules that worked on historical data fail on future data)

---

## Manual Backtesting: Step-by-Step

1. Open TradingView, set chart to your trading timeframe
2. Go to a date 6–12 months ago (scroll left)
3. Use "Bar Replay" (clock icon on toolbar) — hides future price
4. Replay bar by bar
5. When your setup criteria are met, log the trade:
   - Entry price
   - Stop-loss level
   - Target level
   - Advance to trade exit, note result
6. Log in your spreadsheet
7. Repeat for 50+ trades

**Minimum sample size:** 30 trades (statistical significance). Better: 50–100.

---

## Automated Backtesting Framework

```python
import yfinance as yf
import pandas as pd
import numpy as np

class Backtest:
    def __init__(self, symbol, period="2y", interval="1d"):
        self.df = yf.download(symbol, period=period, interval=interval, progress=False)
        self.df.columns = [c[0] for c in self.df.columns]  # flatten multi-index
        self.trades = []
        self.capital = 100000
        self.risk_pct = 0.01  # 1% per trade
    
    def add_indicators(self):
        """Add all indicators your strategy uses"""
        # EMAs
        self.df['ema9'] = self.df['Close'].ewm(span=9).mean()
        self.df['ema21'] = self.df['Close'].ewm(span=21).mean()
        self.df['sma200'] = self.df['Close'].rolling(200).mean()
        
        # RSI
        delta = self.df['Close'].diff()
        gain = delta.where(delta > 0, 0).rolling(14).mean()
        loss = (-delta.where(delta < 0, 0)).rolling(14).mean()
        self.df['rsi'] = 100 - (100 / (1 + gain / loss))
        
        # ATR
        tr = pd.concat([
            self.df['High'] - self.df['Low'],
            (self.df['High'] - self.df['Close'].shift()).abs(),
            (self.df['Low'] - self.df['Close'].shift()).abs()
        ], axis=1).max(axis=1)
        self.df['atr'] = tr.rolling(14).mean()
        
        return self
    
    def check_entry(self, i):
        """
        Define your entry conditions here.
        Return (True, stop_price, target_price) if entry, else (False, None, None)
        """
        row = self.df.iloc[i]
        prev = self.df.iloc[i-1]
        
        # Example: EMA pullback in uptrend
        in_uptrend = row['Close'] > row['sma200'] and row['ema9'] > row['ema21']
        pulled_back = prev['Close'] < prev['ema21'] and row['Close'] > row['ema21']  # reclaim EMA21
        
        if in_uptrend and pulled_back:
            entry = row['Close']
            stop = entry - 1.5 * row['atr']
            target = entry + 3.0 * row['atr']  # 1:2 R:R
            return True, stop, target
        
        return False, None, None
    
    def run(self):
        self.add_indicators()
        
        i = 200  # Start after indicators are stable
        in_trade = False
        entry_price = stop = target = 0
        
        while i < len(self.df):
            row = self.df.iloc[i]
            
            if not in_trade:
                should_enter, stop, target = self.check_entry(i)
                if should_enter:
                    entry_price = row['Close']
                    risk_per_unit = entry_price - stop
                    units = int((self.capital * self.risk_pct) / risk_per_unit)
                    
                    if units > 0:
                        in_trade = True
                        trade = {
                            'entry_date': self.df.index[i],
                            'entry': entry_price,
                            'stop': stop,
                            'target': target,
                            'units': units
                        }
            else:
                # Check exit
                if row['Low'] <= stop:
                    pnl = (stop - entry_price) * trade['units']
                    trade.update({'exit': stop, 'pnl': pnl, 'result': 'stop'})
                    self.trades.append(trade)
                    in_trade = False
                elif row['High'] >= target:
                    pnl = (target - entry_price) * trade['units']
                    trade.update({'exit': target, 'pnl': pnl, 'result': 'target'})
                    self.trades.append(trade)
                    in_trade = False
            
            i += 1
        
        return self
    
    def report(self):
        if not self.trades:
            print("No trades")
            return
        
        df_t = pd.DataFrame(self.trades)
        wins = df_t[df_t['pnl'] > 0]
        losses = df_t[df_t['pnl'] <= 0]
        
        print(f"=== BACKTEST REPORT ===")
        print(f"Total trades: {len(df_t)}")
        print(f"Win rate: {len(wins)/len(df_t)*100:.1f}%")
        print(f"Total P&L: ₹{df_t['pnl'].sum():.0f}")
        print(f"Avg win: ₹{wins['pnl'].mean():.0f}")
        print(f"Avg loss: ₹{losses['pnl'].mean():.0f}")
        print(f"Max drawdown: {self._max_drawdown(df_t):.1f}%")
        
        return df_t
    
    def _max_drawdown(self, df_t):
        equity = self.capital + df_t['pnl'].cumsum()
        rolling_max = equity.expanding().max()
        dd = ((equity - rolling_max) / rolling_max * 100)
        return dd.min()

# Run the backtest
bt = Backtest("HDFCBANK.NS")
bt.run().report()
```

---

## Overfitting: The Biggest Backtesting Trap

**Overfitting** = tuning your strategy parameters to match historical data so well that it works on that data but fails on future data.

```
Example:
You test 1,000 parameter combinations on 2 years of data.
One combination shows 80% win rate.
You assume it will work in the future.
It doesn't — it was random noise, not edge.
```

**Prevention:**
1. **Walk-forward testing:** Train on first 70% of data, test on remaining 30%. Never touch the test set until final validation.
2. **Out-of-sample testing:** Use different stocks/indices than you trained on
3. **Realistic assumptions:** Include commissions, slippage (add 0.05% per trade entry/exit)
4. **Minimum 50 trades per test period** — otherwise results aren't statistically meaningful
5. **Don't over-optimize:** More parameters = more overfitting risk. Keep strategies simple.

---

## TradingView Strategy Tester (No-Code Option)

TradingView has a built-in strategy tester (Pine Script). Write a strategy in Pine Script, apply to any chart, and it shows you backtest results.

```pine
// Simple EMA crossover strategy in Pine Script
//@version=5
strategy("EMA Crossover", overlay=true)

ema9 = ta.ema(close, 9)
ema21 = ta.ema(close, 21)
sma200 = ta.sma(close, 200)

longCondition = ta.crossover(ema9, ema21) and close > sma200
if (longCondition)
    strategy.entry("Long", strategy.long)

exitCondition = ta.crossunder(ema9, ema21)
if (exitCondition)
    strategy.close("Long")

plot(ema9, color=color.blue)
plot(ema21, color=color.orange)
plot(sma200, color=color.red)
```

Apply to Nifty/BankNifty chart and Strategy Tester shows P&L, win rate, drawdown.

---

## Practical Exercise

Pick one strategy from Lessons 21–25. Manually backtest it on BankNifty 15-min chart:

1. Open TradingView, BankNifty 15-min, enable Bar Replay
2. Go back 3 months
3. Apply your setup rules, replay bar by bar
4. Log every qualifying trade (whether you take it or not)
5. After 30 trades: calculate win rate, avg R, expectancy

If expectancy is positive (> 0): strategy is worth developing further.
If negative: revisit setup criteria.

---

**Previous:** [Lesson 35 — Trading Plan](35-trading-plan.md)
**Next:** [Lesson 37 — Paper Trading Framework](37-paper-trading.md)
