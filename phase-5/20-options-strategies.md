# Lesson 20 — Options Strategies

## The Fundamental Question: Buy or Sell?

Before any strategy, answer: **Are you buying premium or selling premium?**

```
Buy premium: You pay upfront. Theta works against you. You need a move.
Sell premium: You receive upfront. Theta works for you. You need calm/slow movement.
```

Most Indian retail traders lose buying options. Most professional Indian traders make money selling options (with hedges).

---

## Strategy 1: Buying Calls and Puts (Directional)

### Long Call
**View:** Strongly bullish. Expect significant move up.
**Setup:** Buy an ATM or slightly OTM call.
**Risk:** Premium paid (max loss).
**Reward:** Unlimited (theoretically).

```
Example:
Nifty at 22,000, Buy 22,100 Call at ₹100 premium
Lot size = 25, Cost = ₹2,500

Break-even at expiry: 22,100 + 100 = 22,200
If Nifty = 22,500 at expiry: Profit = (22,500-22,200) × 25 = ₹7,500
If Nifty = 22,000 at expiry: Loss = ₹2,500 (premium gone)
```

**When to use:** Clear bullish structure, expect 1-2% move up before expiry, IV is LOW (cheap premium).

### Long Put
**View:** Strongly bearish. Expect significant move down.
Mirror image of long call.

**The ATM vs OTM decision:**
- ATM options: Higher premium, but higher delta (moves with market more)
- OTM options: Cheaper, but lower probability. Need bigger move to profit.

**General rule:** ATM is more forgiving. OTM options are lottery tickets — occasionally rewarding but usually losing.

---

## Strategy 2: Covered Call

**View:** Neutral to slightly bullish.
**Setup:** You own the stock → Sell a call option against it.

```
Own 25 shares of RELIANCE at ₹2,800
Sell RELIANCE 2,900 Call at ₹30 premium
Premium received = ₹30 × 25 = ₹750

If RELIANCE stays below 2,900: Keep ₹750 (premium profit)
If RELIANCE goes above 2,900: Shares called away at 2,900, but you keep ₹750 extra
If RELIANCE falls: Stock loss, but ₹750 partially offsets it
```

**Best for:** Long-term investors who want income from their stock holdings.

---

## Strategy 3: Bull Call Spread

**View:** Moderately bullish. Expect moderate move up.
**Setup:** Buy a lower strike call, sell a higher strike call (same expiry).

```
Nifty at 22,000:
Buy 22,000 Call at ₹150
Sell 22,300 Call at ₹60
Net debit = ₹150 - ₹60 = ₹90 (cost = ₹90 × 25 = ₹2,250)

Max profit: (22,300 - 22,000 - 90) × 25 = ₹5,250 (if Nifty > 22,300)
Max loss: ₹2,250 (if Nifty < 22,000)
Break-even: 22,000 + 90 = 22,090
```

**Advantage over naked long call:** Cheaper entry cost, reduced vega risk (IV change affects both legs).
**Disadvantage:** Capped profit.

---

## Strategy 4: Bear Put Spread

**View:** Moderately bearish.
**Setup:** Buy a higher strike put, sell a lower strike put.

Mirror image of bull call spread for bearish views.

---

## Strategy 5: Short Strangle (Income Strategy)

**View:** Neutral. Expect Nifty to stay within a range.
**Setup:** Sell an OTM call AND sell an OTM put (same expiry).

```
Nifty at 22,000, Weekly expiry in 5 days:
Sell 22,400 Call at ₹30
Sell 21,600 Put at ₹25
Net premium = ₹55 × 25 = ₹1,375 received

Profitable if Nifty stays between 21,545 and 22,455
(21,600 - 55 to 22,400 + 55)

Max profit: ₹1,375 (both expire worthless)
Max loss: Theoretically unlimited (if Nifty gaps far outside range)
```

**This is the most popular strategy for professional Indian options sellers.**

**Requirements:**
- High enough IV to get adequate premium
- Nifty in a consolidating/low-volatility regime
- Strict stop-loss rules if either leg gets too deep ITM
- Enough margin (~₹1.5–2L for Nifty strangle)

### Managing the Short Strangle
- **Stop rule:** If either leg premium doubles (₹30 → ₹60), exit that leg
- **Adjustment:** If market moves toward a leg, roll it to a further strike (buy back the threatened leg, sell at a more OTM strike)
- **Exit:** Close both legs when 50–70% of max profit achieved (don't be greedy holding to expiry)

---

## Strategy 6: Iron Condor

**View:** Neutral. Expect range-bound movement.
**Setup:** Short strangle with protection = sell OTM call + buy further OTM call + sell OTM put + buy further OTM put.

```
Nifty at 22,000:
Sell 22,400 Call at ₹30
Buy 22,600 Call at ₹10   (hedge, limits loss on call side)
Sell 21,600 Put at ₹25
Buy 21,400 Put at ₹8     (hedge, limits loss on put side)

Net premium = (30-10) + (25-8) = 20 + 17 = ₹37
Net credit = ₹37 × 25 = ₹925

Max profit: ₹925 (all expire worthless)
Max loss: (200-37) × 25 = ₹4,075 (if Nifty goes past 22,600 or below 21,400)
```

**Advantage over strangle:** Defined risk (lower margin requirement), easier to get approved by broker.
**Disadvantage:** Lower premium collected.

**Best for:** SEBI-compliant lower capital accounts, beginners learning options selling with defined risk.

---

## Strategy 7: Straddle

### Long Straddle (Buy)
**View:** Expecting large move but direction uncertain (event plays).
**Setup:** Buy ATM call + Buy ATM put.

```
Buy 22,000 Call at ₹150
Buy 22,000 Put at ₹140
Total cost = ₹290 × 25 = ₹7,250

Profitable if Nifty moves more than ±290 points by expiry
Break-even: above 22,290 or below 21,710
```

**Use case:** Before RBI policy, Union Budget, election results, major earnings.
**Warning:** IV is already elevated before events, causing vol crush after. Often loses money even if market moves.

### Short Straddle (Sell)
**View:** Expecting very calm market.
**Setup:** Sell ATM call + Sell ATM put.
Higher premium but unlimited risk. Not recommended for beginners.

---

## Which Strategy for Which Situation

```python
def select_strategy(market_view, iv_environment, capital):
    """
    market_view: 'strongly_bullish', 'mildly_bullish', 'neutral', 
                  'mildly_bearish', 'strongly_bearish', 'event_volatile'
    iv_environment: 'high_iv', 'low_iv', 'normal'
    capital: approximate capital available
    """
    
    if market_view == 'strongly_bullish' and iv_environment == 'low_iv':
        return "Long Call (ATM, 2+ weeks to expiry)"
    
    elif market_view == 'mildly_bullish':
        return "Bull Call Spread (defined risk, cheaper)"
    
    elif market_view == 'neutral' and iv_environment == 'high_iv':
        if capital > 200000:
            return "Short Strangle (collect high IV premium)"
        else:
            return "Iron Condor (defined risk, less margin needed)"
    
    elif market_view == 'neutral' and iv_environment == 'normal':
        return "Iron Condor or wait for better opportunity"
    
    elif market_view == 'event_volatile':
        return "Long Straddle BEFORE IV rises (not day before event)"
    
    elif market_view == 'strongly_bearish' and iv_environment == 'low_iv':
        return "Long Put (ATM)"
    
    else:
        return "No clear edge — wait"
```

---

## The Most Important Rules for Options Trading

1. **Never hold weekly options to expiry as a buyer** — theta destroys OTM options in the last day
2. **Take profits at 50%** — don't let winners become losers
3. **Define your max loss before entering** — especially for sellers
4. **Avoid trading options on budget/RBI days as a buyer** — vol crush will hurt
5. **Sell options when India VIX > 20, Buy when India VIX < 13**
6. **Always trade the liquid contracts** — ATM and near-ATM only, OTM spreads widen rapidly

---

## Practical Exercise

Using Sensibull (sensibull.com) in paper trading mode:

1. Set up one Iron Condor on Nifty (current week's expiry)
2. Note the premium received, break-even levels, max loss
3. Over the next 3 days, track: How much did you profit/lose each day?
4. Did you manage it correctly (would you have exited early for 50% profit)?

Paper trade 10 iron condors before placing a real one.

---

**Previous:** [Lesson 19 — Option Chain Reading](19-option-chain.md)
**Next:** [Lesson 21 — Opening Range Breakout](../phase-6/21-orb-strategy.md)
