# Lesson 40 — Smart Money Concepts (SMC) / ICT

## What Is SMC/ICT?

Smart Money Concepts (SMC), popularized by Inner Circle Trader (ICT), is a framework that attempts to model institutional order flow from first principles. It extends Wyckoff concepts with more granular terminology and entry precision.

**Core premise:** Institutions (banks, hedge funds) manipulate retail traders — sweep their stop-losses, create false breakouts — then trade in the opposite direction. Understanding this game lets you trade alongside institutions.

**Caution:** SMC is a conceptual framework, not a scientifically validated system. It has zealous followers and strong critics. Use it as one lens, not the only lens. The concepts that overlap with Wyckoff and price action are more proven than the proprietary SMC vocabulary.

---

## Key SMC Concepts

### Order Blocks

An order block is the **last up-candle before a strong down-move, or the last down-candle before a strong up-move.** It represents where institutions placed their orders.

```
Bearish Order Block:
   ┌─┐  ← last green candle before the big drop
   └─┘
   ↘↘↘↘↘↘  (explosive move down)

When price returns to this green candle zone → institutions sell again → resistance
```

```
Bullish Order Block:
   ↗↗↗↗↗↗  (explosive move up)
   ┌─┐  ← last red candle before the big rise
   └─┘

When price returns to this red candle zone → institutions buy again → support
```

**Note:** This is a more precise version of supply & demand zones (Lesson 09). Order blocks identify the specific candle, not a range. Use whichever you're more comfortable with — they often overlap.

### Fair Value Gap (FVG / Imbalance)

A gap in price where there was an imbalance of buyers vs sellers — price moved so fast that the opposite side didn't have time to transact.

```
Three-candle pattern:
Candle 1: ──── high at 500
Candle 2: gap (massive move up, 500 → 520)  ← FVG between 500 and 510
Candle 3: ──── low at 515

FVG = 500 to 515 (area not traded through in normal two-sided way)
```

Price tends to return to FVGs to "fill" the imbalance. When price returns to an FVG and shows reversal signals → entry.

### Break of Structure (BOS) vs Change of Character (CHoCH)

Both concepts come from Lesson 06 (Trend Structure), but SMC names them:

**BOS (Break of Structure):** Price breaks the previous swing in the same direction as the trend. Trend is continuing.

**CHoCH (Change of Character):** Price breaks the previous swing in the opposite direction. Potential trend reversal.

```
Uptrend BOS: New swing high → trend continues → look for longs
CHoCH: Price breaks below last swing low → trend potentially reversing → reduce longs
```

### Liquidity Pools

Old swing highs and lows accumulate stop-losses from retail traders:
- Above an old high: Buy-stop orders from breakout traders + stop-losses from shorts
- Below an old low: Sell-stop orders from breakdown traders + stop-losses from longs

Institutions "hunt liquidity" — push price to these levels to trigger the orders, fill their own orders at better prices, then reverse.

```
Old high at ₹22,500 (liquidity pool above)
Institutions push price to ₹22,520 (sweeps the stop-losses)
Retail breakout buyers get in
Institutions then sell into this buying
Price reverses back to ₹22,200

Traders who bought the fake breakout at ₹22,510 are now trapped.
```

**This is the stop hunt phenomenon** described in Lesson 05. SMC just gives it more specific language.

---

## The SMC Trading Framework

```
Step 1: Top-down analysis
  - Weekly: What is the premium/discount zone? (Above 50% of weekly range = premium = sell zone)
  - Daily: Find order blocks, FVGs, liquidity pools
  - 1-hour: Fine-tune the entry level

Step 2: Identify bias
  - BOS in direction of higher timeframe = continuation setup
  - CHoCH against higher timeframe = reversal setup (riskier)

Step 3: Entry (the "PD Array")
Price must reach one of these "Premium/Discount" levels:
  - Bullish setup: Price in discount (below 50% of recent range) + at bullish order block or FVG
  - Bearish setup: Price in premium (above 50%) + at bearish order block or FVG

Step 4: Confirmation
  - CHoCH on lower timeframe (e.g., 5-min BOS in direction of trade)
  - Rejection candle
  
Step 5: Execute
  - Entry: at order block or FVG
  - Stop: below order block (beyond liquidity)
  - Target: next liquidity pool (old high/low)
```

---

## SMC vs Other Methods: Honest Comparison

| Concept | SMC Name | Equivalent in This Course |
|---------|---------|--------------------------|
| Order block | Order block | Supply/demand zone (Lesson 09) |
| FVG | Fair value gap | Gap on chart (Lesson 02) |
| BOS/CHoCH | Break of structure | Trend structure (Lesson 06) |
| Liquidity hunt | Liquidity sweep | Fakeout / stop hunt (Lesson 05) |
| Premium/Discount | PD array | Support/resistance zones (Lesson 05) |

SMC is largely a repackaging of existing concepts with new vocabulary. The value is in making the institutional perspective explicit. The risk is that new traders get lost in the vocabulary and miss the underlying logic.

**Recommendation:** Master Lessons 5–12 thoroughly first. Then read SMC as an additional perspective, not a replacement.

---

## Practical Exercise

Open TradingView → **Nifty 50 1-hour chart**.

1. Find the last 3 strong moves (up or down)
2. For each, identify the order block: last candle of opposite color before the move
3. Did price return to any of these order blocks? What happened?
4. Find 2 Fair Value Gaps: look for 3-candle patterns with a gap in the middle
5. Did price attempt to fill the FVG?

---

**Previous:** [Lesson 39 — Algo Trading](39-algo-trading.md)
**Next:** [Lesson 41 — Multi-Timeframe Confluence](41-multi-tf-confluence.md)
