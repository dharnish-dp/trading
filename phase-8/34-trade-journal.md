# Lesson 34 — Trade Journaling

## Why a Journal Is Non-Negotiable

Without a journal:
- You have no data on what actually works for you
- You repeat the same mistakes without noticing
- You can't distinguish lucky periods from skilled ones
- You can't identify your best setups vs your worst

With a journal:
- Your strategy becomes data-driven
- You discover which setups work best for you
- You catch behavioral patterns (revenge trading, overtrading)
- You have an objective record of your progress

**Every professional trader keeps a journal.** No exceptions.

---

## What to Track Per Trade

### Minimum Fields
```
Date/Time | Instrument | Direction (L/S) | Entry | Stop | Target
Actual Exit | P&L (₹) | P&L (R) | Setup Type | Process Score (1–6)
```

### Optional Fields (Add Gradually)
```
Market context | India VIX | Timeframe | Notes on setup quality
Pre-trade emotion (calm/anxious/excited) | Post-trade reflection
Screenshot reference | Mistakes made
```

### The P&L in R (R-multiples)

Express P&L as a multiple of your risk. This normalizes across different position sizes.

```
Risk per trade: ₹1,000 (1% of 1L capital)

Trade A: Won ₹2,000 = +2R
Trade B: Lost ₹1,000 = -1R
Trade C: Won ₹500 = +0.5R
Trade D: Lost ₹500 = -0.5R

Total: +2R (better than looking at rupees, accounts for position sizing)
```

Track R-multiples to measure real edge regardless of capital size.

---

## Journal Template (CSV-Based for Programmers)

```csv
date,time,instrument,direction,setup_type,entry,stop,target,exit,pnl_inr,pnl_r,process_score,notes
2026-06-03,09:52,BANKNIFTY,L,VWAP_pullback,48200,48000,48600,48580,3800,1.9,5,"VWAP held, volume confirmed"
2026-06-04,10:15,NIFTY,S,ORB,22150,22200,22000,22000,3750,3.0,6,"Clean ORB breakdown, full target hit"
2026-06-04,14:30,NIFTY,L,FOMO,22100,22050,22200,-1250,-1.0,2,"FOMO trade, no setup, learned"
```

---

## Analysis Queries to Run on Your Journal

As a programmer, treat your journal as a database.

```python
import pandas as pd

def analyze_journal(csv_path):
    df = pd.read_csv(csv_path)
    
    # Core metrics
    total_trades = len(df)
    wins = df[df['pnl_r'] > 0]
    losses = df[df['pnl_r'] <= 0]
    win_rate = len(wins) / total_trades * 100
    
    avg_win_r = wins['pnl_r'].mean() if len(wins) > 0 else 0
    avg_loss_r = losses['pnl_r'].mean() if len(losses) > 0 else 0
    
    expectancy = (win_rate/100 * avg_win_r) + ((1-win_rate/100) * avg_loss_r)
    
    print(f"=== JOURNAL ANALYSIS ===")
    print(f"Total trades: {total_trades}")
    print(f"Win rate: {win_rate:.1f}%")
    print(f"Avg win (R): {avg_win_r:.2f}")
    print(f"Avg loss (R): {avg_loss_r:.2f}")
    print(f"Expectancy per trade: {expectancy:.3f}R")
    print(f"Total R earned: {df['pnl_r'].sum():.2f}R")
    
    # Best setup types
    print("\n=== BY SETUP TYPE ===")
    by_setup = df.groupby('setup_type').agg(
        trades=('pnl_r', 'count'),
        win_rate=('pnl_r', lambda x: (x > 0).mean() * 100),
        avg_r=('pnl_r', 'mean'),
        total_r=('pnl_r', 'sum')
    ).round(2)
    print(by_setup.sort_values('total_r', ascending=False))
    
    # Process score impact
    print("\n=== BY PROCESS SCORE ===")
    by_process = df.groupby('process_score').agg(
        trades=('pnl_r', 'count'),
        avg_r=('pnl_r', 'mean')
    ).round(2)
    print(by_process)
    
    # Best trading times
    if 'time' in df.columns:
        df['hour'] = pd.to_datetime(df['time']).dt.hour
        by_hour = df.groupby('hour')['pnl_r'].mean().round(2)
        print(f"\n=== AVG R BY HOUR ===\n{by_hour}")

# analyze_journal('trades.csv')
```

This analysis shows you:
- Which setups are actually profitable for YOU
- Whether following your process (high process score) correlates with better R
- What time of day you perform best

---

## Screenshot Rule

For every trade, take a screenshot of the chart at the time of entry. Not after — at the moment you entered.

Why: Memory is unreliable. Your brain will rationalize the entry to match the outcome. The screenshot shows you what the setup actually looked like.

**TradingView:** Ctrl+Alt+S to save chart snapshot.
**Folder structure:** `journal/screenshots/YYYY-MM-DD-INSTRUMENT-LONG-SHORT.png`

---

## The Weekly Review Process

Every weekend (30 min):
1. Open your journal spreadsheet
2. Calculate this week's: trades, win rate, total R, avg process score
3. Run `analyze_journal()` if you have 10+ trades from the week
4. Pick 1 winning trade and 1 losing trade — review both screenshots
5. Write 3 sentences: What worked? What didn't? What to focus on next week?

This 30-minute investment compounds into the most valuable trading skill you have.

---

## Practical Exercise

Create your journal right now. It can be:
- Google Sheets (easiest to start)
- CSV file analyzed with Python (best for data analysis)
- Notion database (good for adding screenshots)

Add the minimum fields. For your next 10 paper trades, fill in every field immediately after closing the trade. After 10 trades, run the analysis. What do you notice?

---

**Previous:** [Lesson 33 — Process Mindset](33-process-mindset.md)
**Next:** [Lesson 35 — Building a Trading Plan](../phase-9/35-trading-plan.md)
