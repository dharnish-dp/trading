# Lesson 38 — Going Live: The Checklist

## This Is the Gate

Going live with real capital is a one-way door in terms of emotional commitment. The following checklist is the gate. All boxes must be checked before you place your first real trade.

Rushing this is the single most common and most preventable cause of early account destruction.

---

## The Going Live Checklist

### Knowledge (Phases 1–5)
```
□ I can explain the trend structure on any chart within 30 seconds
□ I understand what OI, PCR, and max pain mean in the option chain
□ I can calculate Greeks manually (or explain what each one does)
□ I know SEBI rules: lot sizes, margins, settlement dates, physical settlement
□ I can identify my 2 primary setups without hesitation on any chart
```

### Risk Management Setup
```
□ Written trading plan exists and is dated
□ Daily loss limit is defined AND I know what I'll do when it hits (log off)
□ Weekly loss limit defined
□ Position sizing formula memorized and tested
□ Stop-loss placement understood (structural, not arbitrary)
□ I know how to place an SL-M order on Groww before market opens
```

### Paper Trading Results
```
□ Minimum 50 paper trades completed
□ Paper trading journal has at least 4 of 6 weeks positive R
□ Average process score across paper trades ≥ 4.5 / 6
□ Expectancy per trade is positive (calculated from journal data)
□ I've experienced at least 5 consecutive losses in paper trading
  and did NOT revenge trade or deviate from plan
```

### Groww Account Setup
```
□ F&O segment activated
□ Sufficient margin available for chosen strategy
□ Familiar with order placement: limit, market, SL-M, bracket (if available)
□ Know where to find option chain on Groww and NSE India
□ Margin calculator tested for my first planned trade
□ Bank account linked and tested (withdrawal tested at least once)
```

### Mental Readiness
```
□ I accept that my first month of live trading may be negative even if I follow the plan
□ I will not add capital "to recover" if I have a drawdown in the first month
□ I have defined my maximum loss for the first month (if hit, pause and review)
□ I understand that even correct decisions result in losses sometimes
□ I am NOT trading money I cannot afford to lose (rent/EMI money stays out)
```

---

## First Live Trade Protocol

**Start smaller than you think you should.**

```
If you've been paper trading with ₹3,00,000 virtual capital:
First live capital: ₹50,000 (not ₹3,00,000)

Why: The psychological impact of real losses is 5–10× what you expect.
Starting small lets you experience the emotion without catastrophic consequence.
```

**First month goal:** Not profit. Execute your plan with real money. That's it.

If you execute your plan flawlessly and break even or have a small loss in month 1 → you succeeded. You built the most important skill.

If you execute your plan flawlessly and profit in month 1 → bonus.

---

## How to Scale Up

```
Month 1: ₹50,000 live (learn real money psychology)
Month 2–3: ₹1,00,000 if month 1 was disciplined (regardless of P&L)
Month 4–6: ₹2,00,000 if 3 months positive expectancy in journal
Month 7+: Scale based on data, not excitement
```

Never scale up after a winning streak out of excitement. Scale up after reviewing journal data that confirms consistent positive expectancy over 50+ trades.

---

## When to Pause and Return to Paper

Trigger any one of these → stop live trading, return to paper for 2 weeks:
- Month drawdown exceeds 15%
- You've broken your stop-loss rules twice in a week
- You've exceeded daily loss limit and kept trading anyway
- You've traded setups not in your plan for 3+ days running
- You feel you "must make money this week" (financial pressure)

None of these are failures. They are diagnostic signals. The pause is treatment, not punishment.

---

## Groww Live Trading: First Steps

1. Start with equity delivery (not F&O) for your absolute first live trades
2. 1 trade: 10 shares of a Nifty 50 stock, following your swing setup
3. Apply your full plan: entry, stop-loss order placed, target noted
4. When it closes (either stop or target), review against your process checklist
5. Log in journal

After 10 clean equity trades with consistent process → graduate to F&O intraday.

---

## Programmer Angle

```python
# Pre-market readiness check — run this every morning before 9:15
# Verifies your account state and reminds you of key levels

import requests
from datetime import datetime, date

def morning_readiness_check(capital, daily_loss_limit_pct=0.02, open_positions=None):
    """
    Run before market opens. Prints a go/no-go summary.
    """
    open_positions = open_positions or []
    
    print("=" * 50)
    print(f"MORNING CHECK — {date.today()}")
    print("=" * 50)
    
    # Capital check
    daily_loss_limit = capital * daily_loss_limit_pct
    print(f"\nCapital:          ₹{capital:,.0f}")
    print(f"Daily loss limit: ₹{daily_loss_limit:,.0f}")
    print(f"Risk per trade:   ₹{capital * 0.01:,.0f}")
    
    # Open positions from yesterday (if any)
    if open_positions:
        print(f"\n⚠ Open positions from yesterday: {open_positions}")
        print("  Review these before placing new trades.")
    
    # Pre-market checklist
    print("\n--- PRE-MARKET CHECKLIST ---")
    checks = [
        ("Trading plan reviewed", False),
        ("Key levels marked on chart", False),
        ("India VIX checked (nseindia.com)", False),
        ("Gift Nifty direction noted", False),
        ("No major events today (check economic calendar)", False),
        ("Margin available confirmed on Groww", False),
        ("Not tired/stressed/distracted", False),
    ]
    
    all_clear = True
    for check, default in checks:
        answer = input(f"  {check}? (y/n): ").strip().lower()
        if answer != 'y':
            print(f"    → Resolve: {check}")
            all_clear = False
    
    print("\n" + "=" * 50)
    if all_clear:
        print("✓ GO — All checks passed. Trade your plan.")
    else:
        print("✗ NOT READY — Address the above before trading.")
    print("=" * 50)
    
    return all_clear

# Run each morning:
# morning_readiness_check(capital=300000)
```

This forces a structured mental warm-up before each session — the equivalent of a pilot's pre-flight checklist. The discipline of running it every morning is itself a psychological anchor that separates the trading session from the rest of your day.

---

**Previous:** [Lesson 37 — Paper Trading](37-paper-trading.md)
**Next:** [Lesson 39 — Algo Trading Basics](../phase-10/39-algo-trading.md)
