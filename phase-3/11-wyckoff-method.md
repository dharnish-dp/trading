# Lesson 11 — Wyckoff Method

## Who Was Wyckoff?

Richard Wyckoff (1873–1934) was a Wall Street trader and analyst who reverse-engineered how institutional traders accumulate and distribute positions. His work was based on observation of tape-reading and order flow from real institutional activity.

His core insight: **Large operators (institutions) cannot buy/sell their full position in one transaction** — they need time to build positions without moving the market against themselves. This creates recognizable patterns visible on price charts.

---

## The Two Composite Operators

Wyckoff personified the market as two large operators:

**The Composite Man:** A hypothetical entity representing the collective action of all major institutional traders. This "operator" deliberately manipulates price to:
1. Shake out retail traders (stop hunts)
2. Accumulate large positions without paying a premium
3. Mark up price after accumulation is complete
4. Distribute (sell) at high prices to late retail buyers
5. Mark down price after distribution is complete

Understanding the Composite Man's game changes how you read every move.

---

## The Wyckoff Market Cycle

```
Accumulation → Markup → Distribution → Markdown → (repeat)
```

### Phase 1: Accumulation
**Where:** After a downtrend. Price is at low levels.
**What's happening:** Institutions quietly buying large quantities. Price appears boring and stuck in a range.

```
Accumulation schematic:
                PS = Preliminary Support
                SC = Selling Climax (sharp drop, huge volume)
                AR = Automatic Rally (price bounces sharply after SC)
                ST = Secondary Test (price retests SC level, lower volume = weakness fading)
                ...sideways ranging...
                LPS = Last Point of Support (higher low)
                SOS = Sign of Strength (strong rally, breaks out of range)
                JAC = Jump Across the Creek (breakout above resistance)
```

Key events:
- **Selling Climax (SC):** Panic selling on extremely high volume. This is where institutions begin buying from panicking sellers.
- **Spring:** Price briefly breaks below support (stop hunt), then reverses sharply up. This is the Composite Man flushing out weak hands before the real rally.

### Phase 2: Markup
Strong uptrend begins. Price makes HH and HL. Volume expands on up-moves. Retail traders finally notice and buy in. Institutions let price rise as they still have positions.

### Phase 3: Distribution
**Where:** After a prolonged uptrend. Price at high levels.
**What's happening:** Institutions quietly selling. Price appears to still be going up (to attract buyers to sell into).

```
Distribution schematic:
                PSY = Preliminary Supply (first resistance)
                BC = Buying Climax (euphoric buying on huge volume)
                AR = Automatic Reaction (sharp drop)
                ST = Secondary Test (retest of BC level, lower volume)
                ...sideways ranging at highs...
                UTAD = Upthrust After Distribution (fake breakout above range)
                SOW = Sign of Weakness (strong drop, breaks range)
```

Key event:
- **Upthrust After Distribution (UTAD):** Price breaks above resistance (everyone buys the "breakout"), then collapses back. This is the stop hunt that catches late bulls and gives institutions final selling opportunity.

### Phase 4: Markdown
Strong downtrend. Lower highs and lower lows. Retail longs from distribution phase are in losses and selling = accelerates down.

---

## Wyckoff's Three Laws

### Law 1: Supply and Demand
Price rises when demand > supply. Price falls when supply > demand. Simple but profound when applied with volume.

### Law 2: Cause and Effect
Every significant move (effect) requires preparation time (cause). The longer the accumulation, the bigger the markup. The longer the distribution, the bigger the markdown.

```
Small consolidation (1 week) → small breakout move (few percent)
Large consolidation (months) → large trend move (30–50%)
```

**Application:** Don't enter on small bases. Wait for properly formed structures.

### Law 3: Effort vs. Result
Volume = effort. Price move = result.

- High volume + large price move = harmony (normal)
- High volume + small/no price move = **divergence** (absorption by opposite side)
- Low volume + large price move = low-conviction move (likely to reverse)

---

## Spring Pattern (High Probability Setup)

The Spring is the most tradable Wyckoff pattern:

1. Price in accumulation range for weeks/months
2. Price breaks below support (everyone's stop-loss triggers)
3. Price immediately reverses and closes back above support
4. Volume is high on the break but price can't stay down
5. This is institutions absorbing all the panic selling

```
─────────────────────  ← support line
          ↓  (spring: price breaks below)
         ↓
          ↑↑  (rapid recovery above support)
─────────────────────
          ← entry here, stop below the spring low
```

**Entry:** On the reversal back above support, or on retest of support from above.
**Stop:** Below the spring low.
**Target:** Top of the accumulation range, then the broader markup move.

---

## Upthrust Pattern (Bearish Version of Spring)

1. Price in distribution range at highs
2. Price breaks above resistance (everyone's FOMO triggers)
3. Price immediately reverses and closes back below resistance
4. This is institutions distributing (selling) into buying panic

---

## Wyckoff in Indian Markets

Wyckoff works in Indian markets because:
- FII (Foreign Institutional Investors) and DII (Domestic Institutional Investors) are the Composite Man
- Their buying/selling creates identifiable accumulation/distribution phases
- Nifty and BankNifty both show clear Wyckoff structures on weekly/monthly charts

**Where to look:**
- Nifty 50 Weekly chart: identify which phase the market is in
- Individual stocks: after large corrections, look for accumulation before any trade

---

## Practical Exercise

Open TradingView → **RELIANCE or SBI Daily chart**, go back 3 years.

1. Identify at least 1 accumulation phase and 1 distribution phase
2. Find any spring patterns — did price break support then reverse?
3. Find any upthrusts — did price break resistance then reverse?
4. For the accumulation phase: When was the breakout? What did volume look like?

Take screenshots and annotate them. Building this pattern library in your brain is the goal.

---

## Programmer Angle

```python
def detect_spring(df, range_lookback=20, break_pct=0.005):
    """
    Detect spring pattern:
    - Price has been in range for lookback period
    - Price briefly breaks below range low
    - Price closes back above range low
    """
    springs = []
    
    for i in range(range_lookback, len(df)):
        window = df.iloc[i-range_lookback:i]
        range_low = window['Low'].min()
        range_high = window['High'].max()
        range_size = range_high - range_low
        
        # Check if price was actually ranging (not a strong trend)
        price_change = abs(df['Close'].iloc[i-range_lookback] - df['Close'].iloc[i-1])
        if price_change > range_size * 0.5:
            continue  # Skip if it's a trending market
        
        current_low = df['Low'].iloc[i]
        current_close = df['Close'].iloc[i]
        
        # Spring: candle low breaks below range_low but closes back above
        if current_low < range_low * (1 - break_pct) and current_close > range_low:
            springs.append({
                'date': df.index[i],
                'range_low': round(range_low, 2),
                'spring_low': round(current_low, 2),
                'close': round(current_close, 2),
                'entry': round(current_close, 2),
                'stop': round(current_low * 0.998, 2)
            })
    
    return springs
```

---

**Previous:** [Lesson 10 — Price Action](10-price-action.md)
**Next:** [Lesson 12 — Order Flow & Market Profile](12-order-flow-market-profile.md)
