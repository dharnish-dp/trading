# Lesson 09 — Supply & Demand Zones

## Why S&D Zones Beat Basic S/R

Basic S/R is drawn at price levels where price bounced. Supply & Demand (S&D) zones go deeper — they identify the **exact price zones where institutions placed large orders**, causing explosive moves. This is more precise and more predictive.

**The difference:**
- S/R: "Price bounced here 3 times, it might again"
- S&D: "Institutions had unfilled orders here. When price returns, those orders are still there"

---

## What Creates a Supply or Demand Zone

### Demand Zone (Buy Zone)
Price was in a range (base), then **launched upward strongly**. That base = where institutional buy orders existed. When price returns to that base, remaining buy orders fill = price bounces.

```
        ↗↗↗↗↗↗  ← explosive move up (institutions bought)
   ┌────┐
   │base│         ← DEMAND ZONE (buy zone)
   └────┘
      ↑ price returns here → buyers still present → bounce
```

### Supply Zone (Sell Zone)
Price was in a range (base), then **dropped strongly**. That base = where institutional sell orders existed. When price returns to that base, remaining sell orders fill = price drops again.

```
   ┌────┐
   │base│         ← SUPPLY ZONE (sell zone)
   └────┘
   ↘↘↘↘↘↘  ← explosive move down (institutions sold)
      ↑ price returns here → sellers still present → rejection
```

---

## How to Identify a Valid Zone

The zone is the **consolidation (base) that preceded the explosive move**, not the move itself.

### Valid Zone Criteria
1. **Strong explosive move away** — the move from the base must be significant (at least 3–5 candles clearly moving away, or one very large candle)
2. **Few candles in the base** — a tight base (1–4 candles) is stronger than a long consolidation (which has been "used up")
3. **First return test** — the first time price returns to a zone is the strongest reaction. Each subsequent test weakens the zone.
4. **The base candles should be small** — big candles in the base = zone was already tested, weaker

### Zone Boundaries
- **Proximal edge (near edge):** The edge closest to current price — this is where you enter
- **Distal edge (far edge):** The farthest point of the zone — this is where you stop-loss beyond

```
For a demand zone:
  Distal edge (bottom of zone) → ──────  [zone body] ← enter here
  Proximal edge (top of zone)  → ──────  
  
Current price is ABOVE this zone, falling toward it
Enter when price reaches proximal edge
Stop below distal edge
```

---

## Zone Types

### Drop-Base-Rally (DBR) = Demand Zone
Price drops → forms small base → rallies strongly. The base is your demand zone.

### Rally-Base-Drop (RBD) = Supply Zone
Price rallies → forms small base → drops strongly. The base is your supply zone.

### Rally-Base-Rally (RBR) = Continuation Demand
Price rallying → brief pause/base → continues rallying. Weaker than DBR but still valid.

### Drop-Base-Drop (DBD) = Continuation Supply
Price dropping → brief pause → continues dropping. Weaker than RBD but still valid.

---

## S&D Zone vs S/R Level: Key Difference

```
S/R Level: Price frequently tested, acted as boundary
  → Horizontal line at that level

S&D Zone: The base BEFORE the explosion
  → Box/zone representing the consolidation area
  → First test = strong reaction
  → If zone was "consumed" by multiple tests, it's no longer valid
```

This is why S&D is more precise: the zone has limited "uses." Once price has passed through a zone multiple times, it's invalid. A fresh S&D zone is much stronger.

---

## Freshness Matters

**Fresh zone:** Price has never returned to it after the initial move. Full order inventory still there.

**Tested zone:** Price has returned once and bounced. Some orders filled, still valid.

**Broken zone:** Price has passed through it without bouncing. Orders consumed, zone invalid.

```
Use:
✓ Fresh zones = highest priority
✓ Tested once = valid
✗ Tested 3+ times = avoid
✗ Price consolidated through it = invalid
```

---

## How to Draw Zones on TradingView

1. Identify the explosive move (3+ candle strong move in one direction)
2. Look left to find the base (the consolidation before the move)
3. Draw a rectangle covering the HIGH and LOW of the base candles
4. Extend the rectangle to the right
5. When price enters this zone = potential entry

On TradingView: Use "Rectangle" drawing tool. Draw from the zone's distal to proximal edge horizontally.

---

## Entering at S&D Zones

### Aggressive Entry (Limit Order)
Place a limit order at the proximal edge. You may not see price reach your entry (price reverses before touching zone) — but when it fills, you're in at the best price.

**Best for:** High confidence zones, high R:R setups.

### Conservative Entry (Wait for Confirmation)
Wait for price to enter the zone AND show a reversal candle (hammer, engulfing). Enter on that candle's close.

**Best for:** Beginners, learning to trust zones.

### Stop and Target
- **Stop:** Just beyond the distal edge (a few ticks/points beyond the zone)
- **Target:** The next significant supply/demand zone or key S/R level

---

## S&D in Multi-Timeframe Context

Higher timeframe zones overpower lower timeframe zones.

```
Daily demand zone at 48,000 (BankNifty)
  → Very strong, likely held even if 15-min structure is bearish

15-min supply zone at 48,500
  → Weaker. If daily is bullish and 15-min shows supply → only light resistance
```

Trade with the higher timeframe zone, use lower timeframe for entry precision.

---

## Practical Exercise

Open TradingView → **HDFC Bank Daily chart**.

1. Look back 1 year. Find 3 strong explosive moves (either up or down)
2. For each, look left and find the base (the zone)
3. Draw a rectangle around the base
4. Check: Has price returned to this zone? What happened?
5. Find one zone that hasn't been tested yet (fresh zone) — that's your watchlist entry

---

## Programmer Angle

```python
def find_sd_zones(df, min_move_pct=2.0, max_base_candles=5):
    """
    Identify supply and demand zones.
    A zone = tight base followed by explosive move.
    """
    zones = []
    
    for i in range(max_base_candles, len(df) - 1):
        # Check for explosive move starting from bar i
        base_high = df['High'].iloc[i-max_base_candles:i].max()
        base_low = df['Low'].iloc[i-max_base_candles:i].min()
        base_size = (base_high - base_low) / base_low * 100  # %
        
        # Next candle should be explosive
        next_move_pct = abs(df['Close'].iloc[i] - df['Open'].iloc[i]) / df['Open'].iloc[i] * 100
        
        if base_size < 0.5 and next_move_pct >= min_move_pct:
            # Explosive bullish move = demand zone
            if df['Close'].iloc[i] > df['Open'].iloc[i]:
                zones.append({
                    'type': 'demand',
                    'top': base_high,
                    'bottom': base_low,
                    'date': df.index[i],
                    'explosive_move': next_move_pct
                })
            # Explosive bearish move = supply zone
            else:
                zones.append({
                    'type': 'supply',
                    'top': base_high,
                    'bottom': base_low,
                    'date': df.index[i],
                    'explosive_move': next_move_pct
                })
    
    return zones
```

---

**Previous:** [Lesson 08 — Moving Averages](../phase-2/08-moving-averages.md)
**Next:** [Lesson 10 — Price Action Trading](10-price-action.md)
