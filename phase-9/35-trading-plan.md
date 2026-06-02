# Lesson 35 — Building a Trading Plan

## What a Trading Plan Is

A trading plan is your complete rulebook — every decision pre-made before markets open. When you're in a trade, emotions run high and reasoning degrades. The plan is written by your rational self to govern your emotional self.

It is not a document you write once and forget. It evolves as you learn, but every change must be made outside market hours and based on data.

---

## Trading Plan Template (Fill This In)

```
=== MY TRADING PLAN ===
Version: 1.0
Last Updated: [date]

--- IDENTITY ---
My trading style: [Intraday / Swing / Positional]
Primary markets: [NSE Equity / Nifty F&O / BankNifty F&O]
Primary timeframes: [Daily for bias, 15-min for entry]
Trading session: [09:45–11:30 and 14:00–15:00, avoid 11:30–14:00]
Broker: Groww

--- CAPITAL ---
Total trading capital: ₹[X]
Max risk per trade: 1% = ₹[Y]
Max trades per day: [3]
Max capital in a single position: 20%
Reserved buffer (undeployed): 30%

--- MARKET REGIME IDENTIFICATION ---
Before market open, classify today:
  - Trending? (Gap + VWAP sloping + ORB directional)
  - Ranging? (Gap <0.3%, VWAP flat, price oscillating)
  - High-vol? (India VIX > 18)

--- SETUP CRITERIA ---
Setup 1: VWAP Pullback Long
  Entry: Price above VWAP, VWAP sloping up, price pulls to VWAP,
         reversal candle on volume
  Stop: Below reversal candle low
  Target: Prior high or ORH
  Minimum R:R: 1:2

Setup 2: ORB Breakout
  Entry: After 9:45, price closes above ORH (or below ORL) with volume
  Stop: Opposite end of OR
  Target: 1× OR height from breakout
  Minimum R:R: 1:1.5

Setup 3: [Add your own as you develop]

--- PRE-TRADE CHECKLIST (run before EVERY trade) ---
□ Is this setup in my plan?
□ Did I calculate position size?
□ Did I set the stop-loss order?
□ What is the R:R?
□ Am I emotional (angry/anxious/overconfident)?
□ Is it within my allowed trading hours?
If any box is unchecked → DO NOT TRADE.

--- DAILY LOSS LIMIT ---
Daily loss limit: 2% = ₹[Z]
If hit: Close all positions. Log off. Done for the day. No exceptions.

--- WEEKLY LOSS LIMIT ---
Weekly loss limit: 5%
If hit: Reduce position size to 50% for remainder of week.

--- EXIT RULES ---
Take profit: At target level defined before entry, or when pattern invalidated
Stop-loss: Pre-placed hard stop. NEVER moved against me.
Time exit: If trade not moving after [X hours/days], exit.
End of day: All intraday positions closed by 15:20.

--- WHAT I DO NOT TRADE ---
□ First 30 minutes of day (09:15–09:45)
□ Last 15 minutes of day (15:15–15:30)
□ Within 2 days of RBI policy / Budget / Election results
□ Stocks with earnings in next 3 days (for swing trades)
□ Setups that don't meet ALL checklist criteria

--- JOURNALING ---
Log every trade in my journal within 1 hour of closing.
Weekly review: Every Sunday, 30 minutes.
Monthly review: Last Sunday of month, 45 minutes.
```

---

## Common Mistakes in Trading Plans

1. **Too vague** — "Buy when chart looks good" is not a rule. Rules must be binary: yes/no, checkable in under 10 seconds.
2. **Too many setups** — A plan with 10 setups gives you 10 ways to excuse any trade. Start with 2. Master them before adding more.
3. **No "what I don't trade" section** — Defining exclusions is as important as entries. Writing "I don't trade the first 15 minutes" forces you to skip impulsive open-bell entries.
4. **Written once, never consulted** — The plan only works if you open it before every session. If it's not referenced daily, it doesn't exist.
5. **Changing rules after a loss** — "This rule doesn't work, I'll remove it" after 2 losses. Wait for 20+ trade sample before any rule change. Short-term feedback is noise.
6. **No explicit loss limits** — Most beginner plans describe entries and exits but say nothing about daily/weekly loss limits. Without hard limits, emotional trading takes over on bad days.

---

## Rules for Updating the Plan

1. **Never change rules during a trade or same day**
2. Changes only after reviewing journal data (minimum 20+ trade sample)
3. Change one variable at a time (otherwise you can't isolate what improved)
4. Test changes in paper trading first

---

## Market Regime as the First Decision Each Day

Before any trade, answer one question: **What market regime is today?**

```python
# Daily routine (before 9:15)
def morning_analysis():
    """
    Run this every morning before market opens.
    Fill in manually by reading charts.
    """
    checks = {
        'gift_nifty_direction': input("Gift Nifty gap direction (+/-/flat): "),
        'india_vix': float(input("India VIX: ")),
        'nifty_vs_200sma': input("Nifty above/below 200 SMA: "),
        'fii_yesterday': input("FII net (buy/sell): "),
        'major_event_today': input("Any major event today (Y/N): "),
    }
    
    regime = "trending" if abs(float(checks['gift_nifty_direction'])) > 0.3 else "ranging"
    high_vol = checks['india_vix'] > 18
    
    print(f"\n=== MARKET REGIME: {regime.upper()} {'| HIGH VOL' if high_vol else ''} ===")
    
    if checks['major_event_today'] == 'Y':
        print("⚠ MAJOR EVENT TODAY — Consider reducing size or avoiding F&O options buying")
    
    if checks['fii_yesterday'] == 'sell':
        print("⚠ FII net sellers yesterday — Market has headwind")
    
    return regime, high_vol
```

---

## Practical Exercise

Write your first trading plan right now. Use the template above. It doesn't need to be perfect — it needs to exist.

Fill in:
1. Your style (start with swing trading daily charts if you can only check charts 1–2x per day; intraday if you can monitor full session)
2. Your capital allocation
3. At least 2 setups you'll focus on (from Lessons 21–25)
4. Pre-trade checklist
5. Loss limits

Date it. Save it. Refer to it before every session.

---

## Programmer Angle

```python
# Trading plan as a data structure — makes rules machine-checkable

from dataclasses import dataclass, field
from typing import List
from datetime import time

@dataclass
class Setup:
    name: str
    direction: str  # 'long' or 'short' or 'both'
    entry_conditions: List[str]  # human-readable, acts as checklist
    stop_type: str  # 'structural' | 'atr' | 'fixed_pct'
    min_rr: float
    valid_timeframes: List[str]
    invalid_conditions: List[str]  # when NOT to take this setup

@dataclass
class TradingPlan:
    version: str
    trading_style: str  # 'intraday' | 'swing' | 'positional'
    primary_markets: List[str]
    trading_capital: float
    risk_per_trade_pct: float = 0.01
    max_trades_per_day: int = 3
    max_position_pct: float = 0.20
    daily_loss_limit_pct: float = 0.02
    weekly_loss_limit_pct: float = 0.05
    
    trading_hours_start: time = time(9, 45)
    trading_hours_end: time = time(15, 0)
    avoid_first_minutes: int = 30   # avoid 9:15–9:45
    avoid_last_minutes: int = 30    # avoid 15:00–15:30
    
    setups: List[Setup] = field(default_factory=list)
    excluded_conditions: List[str] = field(default_factory=list)
    
    def risk_amount(self):
        return self.trading_capital * self.risk_per_trade_pct
    
    def check_trade(self, proposed_trade: dict) -> tuple:
        """Returns (allowed: bool, reason: str)"""
        from datetime import datetime
        now = datetime.now().time()
        
        if not (self.trading_hours_start <= now <= self.trading_hours_end):
            return False, f"Outside trading hours ({self.trading_hours_start}–{self.trading_hours_end})"
        
        if proposed_trade.get('rr', 0) < min(s.min_rr for s in self.setups if s.name == proposed_trade.get('setup')):
            return False, f"R:R {proposed_trade.get('rr')} below minimum"
        
        if proposed_trade.get('setup') not in [s.name for s in self.setups]:
            return False, f"Setup '{proposed_trade.get('setup')}' not in plan"
        
        return True, "Trade meets plan criteria"

# Build your plan
my_plan = TradingPlan(
    version="1.0",
    trading_style="intraday",
    primary_markets=["NSE:BANKNIFTY-INDEX", "NSE:NIFTY50-INDEX"],
    trading_capital=300000,
    setups=[
        Setup(
            name="VWAP_pullback",
            direction="both",
            entry_conditions=[
                "Price > VWAP and VWAP sloping up (long)",
                "Reversal candle at VWAP",
                "Volume > 20-period average"
            ],
            stop_type="structural",
            min_rr=2.0,
            valid_timeframes=["5min", "15min"],
            invalid_conditions=["India VIX > 20", "Within 15min of RBI/event"]
        ),
        Setup(
            name="ORB_breakout",
            direction="both",
            entry_conditions=[
                "After 9:45",
                "Close above ORH (or below ORL)",
                "Volume 1.5x average on breakout candle"
            ],
            stop_type="structural",
            min_rr=1.5,
            valid_timeframes=["5min", "15min"],
            invalid_conditions=["OR height < 50 points (BankNifty)"]
        )
    ],
    excluded_conditions=[
        "First 30 minutes (9:15–9:45)",
        "Last 30 minutes (15:00–15:30)",
        "2 days before/after RBI policy",
        "Budget day",
        "Individual stock earnings ± 3 days"
    ]
)

print(f"Daily loss limit: ₹{my_plan.daily_loss_limit_pct * my_plan.trading_capital:,.0f}")
print(f"Risk per trade: ₹{my_plan.risk_amount():,.0f}")
```

---

**Previous:** [Lesson 34 — Trade Journaling](../phase-8/34-trade-journal.md)
**Next:** [Lesson 36 — Backtesting](36-backtesting.md)
