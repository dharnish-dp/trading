# Lesson 18 — Options Greeks

## What Greeks Are

Greeks are partial derivatives of the option pricing formula — they measure **how the option price changes in response to different factors**. As a programmer, think of them as sensitivity coefficients.

```python
option_price = f(underlying_price, strike, time_to_expiry, volatility, risk_free_rate)

Delta = ∂price/∂underlying      # sensitivity to underlying price
Theta = ∂price/∂time            # sensitivity to time passing
Vega  = ∂price/∂volatility      # sensitivity to volatility change
Gamma = ∂delta/∂underlying      # rate of change of delta
Rho   = ∂price/∂interest_rate   # sensitivity to interest rate (minor)
```

---

## Delta (Δ)

### What It Measures
How much the option price changes for a ₹1 change in the underlying.

```
Call Delta: 0 to +1
Put Delta: -1 to 0
```

### Values and Their Meaning

| Delta | Moneyness | Meaning |
|-------|-----------|---------|
| ~0.5 | ATM | Premium changes ₹0.50 per ₹1 move in Nifty |
| ~0.7–0.9 | Deep ITM | Behaves almost like owning the stock |
| ~0.1–0.3 | Deep OTM | Low sensitivity, mostly time value |

### Practical Use

**Delta as probability proxy:** An option with Delta = 0.30 has approximately 30% probability of expiring ITM.

```
OTM Call with Delta 0.10 = ~10% chance of expiring in the money
ATM Call with Delta 0.50 = ~50% chance
```

**Delta hedging:** If you sell a call with delta 0.40 and want to be delta-neutral, you buy 0.40 × lot size units of the underlying. Not practical for retail traders but the concept explains institutional behavior.

**Portfolio Delta:** If you have multiple options, sum their deltas. Tells you net directional exposure.

```python
position_delta = sum(option.delta * lots for option in portfolio)
# Positive = net long (profits if market goes up)
# Negative = net short (profits if market goes down)
```

---

## Theta (Θ) — Time Decay

### What It Measures
How much option value is lost per day due to time passing. Always negative for buyers.

```
Daily Theta = how much premium you lose per day (as buyer) or gain (as seller)
```

### Theta in Numbers

```
ATM Nifty Weekly Option on Monday (4 days to expiry):
Option premium ≈ ₹150
Theta ≈ ₹15/day (approximately, accelerates near expiry)

By Thursday (expiry), if Nifty doesn't move much:
Monday: ₹150
Tuesday: ₹135 (lost ₹15)
Wednesday: ₹110 (losing more as expiry approaches)
Thursday morning: ₹50 (mostly intrinsic + tiny time value)
Thursday close: ₹0 (if OTM) or intrinsic value only
```

### Theta Acceleration
Theta is NOT linear. It accelerates exponentially as expiry approaches.

```
Time to expiry:    30 days → 20 days → 10 days → 5 days → 1 day
Daily theta loss:  ₹5      → ₹7      → ₹12     → ₹20    → ₹50+
```

This is **the most important concept for Indian weekly options traders.** Buyers lose money every day just by holding. Sellers gain every day just by holding.

### Theta as Your Enemy (Buyer) or Friend (Seller)

**Option buyer's challenge:** You can be right about direction but still lose money because Theta erodes your premium faster than the underlying moves.

**Option seller's edge:** You collect premium and theta works for you every day. Even if the market moves slightly against you, slow theta decay might still keep you profitable.

---

## Vega (ν)

### What It Measures
How much option price changes for a 1% change in implied volatility (IV).

```
Vega of +₹50 means: if IV rises by 1%, option gains ₹50
```

### Implied Volatility (IV)

IV is the market's expectation of future volatility, baked into option price. It's the input to the Black-Scholes model that makes the theoretical price equal the market price.

**India VIX (Fear Index):** NSE publishes India VIX, the implied volatility of Nifty options.
- High India VIX (>20) = market fearful, options expensive
- Low India VIX (<12) = market calm, options cheap
- Normal range: 12–20

### Vega Implications

**When IV rises (India VIX rises):**
- Option premiums increase
- Good for buyers (premium you paid is now worth more)
- Bad for sellers (premium you received is now worth less on mark-to-market)

**When IV falls (India VIX falls):**
- Option premiums decrease
- Bad for buyers (even if market moved your way, premium may not increase)
- Good for sellers

**The vol crush phenomenon:**
Before major events (RBI policy, budget, elections, results), IV rises dramatically. After the event, IV collapses back.

```
Before RBI event: Nifty ATM option = ₹250 (high IV)
After announcement: Nifty ATM option = ₹120 (IV crashes)
Even if Nifty moved 100 points in your favor, you might still lose on long options
```

**Implication:** Buying options just before a major event is often a trap. IV is already high and collapses after.

---

## Gamma (Γ)

### What It Measures
Rate of change of Delta. Delta is not constant — it changes as the underlying moves.

```
Gamma = ∂Delta/∂Underlying

If Delta = 0.40 and Gamma = 0.05:
When Nifty rises ₹1, new Delta = 0.40 + 0.05 = 0.45
When Nifty rises another ₹1, new Delta = 0.45 + 0.05 = 0.50 (becoming ATM)
```

### Where Gamma Is Highest
- ATM options have the highest gamma
- Near expiry, gamma explodes (options become very sensitive to underlying moves)

### Gamma Implications

**For buyers:** High gamma = your option gains delta rapidly as price moves your way (acceleration). Near-expiry ATM options become like a lottery ticket — small further move can make them very valuable.

**For sellers:** High gamma = risk increases rapidly if price moves against you. Selling ATM options near expiry is the highest gamma risk.

**Gamma scalping:** Professional market makers trade delta-neutral but profit from gamma. Advanced topic, beyond our scope for now.

---

## Greeks Summary Table

| Greek | Buyer Impact | Seller Impact | Highest At |
|-------|-------------|--------------|------------|
| Delta | Gains if right direction | Losses if wrong direction | ITM |
| Theta | Enemy — loses ₹/day | Friend — gains ₹/day | ATM, near expiry |
| Vega | Gains if IV rises | Loses if IV rises | ATM, longer dated |
| Gamma | Gains as delta increases | Danger near expiry | ATM, near expiry |

---

## Greeks in Practice: Decision Framework

Before buying or selling an option, answer:

```python
def option_viability_check(option_type, market_view, days_to_expiry, current_iv, iv_rank):
    """
    option_type: 'buy' or 'sell'
    market_view: 'directional' or 'neutral'
    days_to_expiry: int
    current_iv: float (India VIX or stock IV)
    iv_rank: float (0-100, current IV vs 1-year range)
    """
    
    if option_type == 'buy':
        # Need: low IV (cheap premium), enough time for move, clear direction
        if iv_rank > 70:
            return "CAUTION: IV is high. Premium expensive. Consider selling instead."
        if days_to_expiry < 3:
            return "DANGER: Theta will destroy premium. Avoid buying near expiry."
        if market_view == 'directional':
            return "OK: Low IV, directional view, reasonable time. Buying makes sense."
    
    elif option_type == 'sell':
        # Need: high IV (expensive premium), neutral view, enough time
        if iv_rank < 30:
            return "CAUTION: IV is low. Premium thin. Reward may not justify risk."
        if market_view == 'directional':
            return "CONSIDER: Selling with directional bias needs spread to limit risk."
        return "OK: High IV, neutral view. Selling makes sense."
```

---

## Practical Exercise

Visit **Sensibull** (sensibull.com — free tier) or NSE India option chain.

For Nifty ATM option (nearest expiry):
1. Find the current Delta, Theta, Vega, Gamma (Sensibull shows these)
2. Calculate: If Nifty moves +100 points from here, how much does the ATM call increase? (Delta × 100)
3. If you hold the option for 1 more day without any move, how much do you lose? (Theta)
4. Check India VIX on NSE. Is it high or low compared to the past month?

---

## Programmer Angle

```python
from scipy.stats import norm
import numpy as np

def calculate_greeks(S, K, T, r, sigma, option_type='call'):
    """Full Greeks calculation using Black-Scholes"""
    d1 = (np.log(S/K) + (r + 0.5*sigma**2)*T) / (sigma * np.sqrt(T))
    d2 = d1 - sigma * np.sqrt(T)
    
    if option_type == 'call':
        delta = norm.cdf(d1)
        theta = (-(S * norm.pdf(d1) * sigma) / (2 * np.sqrt(T))
                 - r * K * np.exp(-r*T) * norm.cdf(d2)) / 365
    else:
        delta = norm.cdf(d1) - 1
        theta = (-(S * norm.pdf(d1) * sigma) / (2 * np.sqrt(T))
                 + r * K * np.exp(-r*T) * norm.cdf(-d2)) / 365
    
    gamma = norm.pdf(d1) / (S * sigma * np.sqrt(T))
    vega = S * norm.pdf(d1) * np.sqrt(T) / 100  # per 1% IV change
    
    return {
        'delta': round(delta, 4),
        'gamma': round(gamma, 6),
        'theta': round(theta, 4),  # per day
        'vega': round(vega, 4),    # per 1% IV change
    }

# Nifty at 22,000, ATM 22,000 Call, 7 days, 7% risk-free, 14% IV
greeks = calculate_greeks(S=22000, K=22000, T=7/365, r=0.07, sigma=0.14, option_type='call')
print("ATM Call Greeks:")
for k, v in greeks.items():
    print(f"  {k}: {v}")
```

---

**Previous:** [Lesson 17 — Options Basics](17-options-basics.md)
**Next:** [Lesson 19 — Option Chain Reading](19-option-chain.md)
