# Lesson 01 — Markets 101

## What Is a Financial Market?
A financial market is a system where buyers and sellers exchange financial instruments (stocks, derivatives, commodities) at prices determined by supply and demand. You are never "buying from the company" in secondary markets — you are buying from another trader who wants to sell.

---

## Indian Market Structure

```
SEBI (Securities and Exchange Board of India)
  └── Regulates all markets
       ├── NSE (National Stock Exchange) — primary exchange
       ├── BSE (Bombay Stock Exchange) — oldest, less liquid
       └── MCX (Multi Commodity Exchange) — commodities
```

**SEBI** = India's equivalent of the US SEC. All brokers, exchanges, and listed companies answer to SEBI. Rules updated regularly at sebi.gov.in.

**NSE vs BSE:**
- NSE has higher liquidity (more buyers and sellers) — always prefer NSE for execution
- BSE is older but used for some SME stocks
- Same stocks are listed on both, but NSE prices are slightly tighter
- Index: NSE = Nifty 50, BSE = Sensex 30

**MCX:**
- Commodities only: Gold, Silver, Crude Oil, Natural Gas, Copper
- Different from equity markets in behavior
- Useful hedge instrument, not where beginners should start

---

## What Can You Trade on Groww?

| Instrument | What It Is | Groww Support |
|------------|-----------|---------------|
| Stocks (Equity) | Ownership in a company | Yes |
| ETFs | Basket of stocks, trades like a stock | Yes |
| Mutual Funds | Managed basket, priced once per day | Yes (not for trading) |
| Futures (F&O) | Contract to buy/sell at future price | Yes (F&O segment) |
| Options (F&O) | Right to buy/sell at a price | Yes (F&O segment) |
| Commodities | Gold, Crude, etc. via MCX | No (Groww doesn't support MCX as of 2025) |
| Crypto | BTC, ETH, etc. | No (regulated separately in India) |

> **Groww Note:** Groww supports Equity + F&O on NSE/BSE. For MCX or advanced options analytics, you'll need a secondary tool like Sensibull or switch broker later. Groww's F&O interface is functional but simpler than Zerodha's.

---

## How an Order Actually Works

When you tap "Buy" on Groww, this is the exact sequence:

```
You tap Buy (Groww App)
  → Groww OMS (Order Management System) receives order
  → Sent to NSE via FIX protocol
  → NSE Matching Engine (NEAT system) matches your order with a seller
  → Trade confirmed → Settlement begins
  → T+1 settlement: shares arrive in your demat on next business day
```

**Demat Account:** Your digital locker for shares. Managed by CDSL or NSDL (depositories). Groww uses CDSL. Think of it as a database row with your holdings.

**Trading Account:** Used to place orders. Connected to your bank and demat.

---

## Order Types (Know All of These)

### Market Order
- Executes immediately at best available price
- Use when: you need to enter/exit fast and price doesn't matter much
- Risk: in illiquid stocks, you can get a bad fill (slippage)
- Groww: "Market" option in order form

### Limit Order
- Executes only at your specified price or better
- Use when: you want price control, not urgency
- Can remain open until cancelled (GTC) or end of day (GTD)
- Groww: "Limit" option in order form

### Stop-Loss Order (SL)
- Triggers a market order when price hits your trigger price
- Use when: protecting a position from moving against you
- Example: You bought at ₹500, set SL trigger at ₹480 → if price falls to ₹480, market order fires
- Risk: In fast markets, can execute well below ₹480 (gap risk)

### Stop-Loss Limit (SL-M vs SL)
- SL: Trigger → Market order (guaranteed execution, uncertain price)
- SL-M on Groww: Same behavior
- SL with limit price: Trigger → Limit order (no guaranteed fill but price control)
- For liquid stocks/indices: SL (market) is fine. For illiquid: use SL with limit.

### AMO (After Market Orders)
- Placed outside 09:15–15:30
- Executed at market open next day
- Groww supports AMO

---

## Segments You Need to Enable on Groww

By default, Groww only gives you equity segment. To trade F&O:
1. Go to Groww App → Profile → Account → Segments
2. Request F&O activation
3. Upload income proof (ITR or bank statement showing ₹6L+ annual income, or net worth ₹50L+)
4. SEBI requires this — takes 1–3 days

---

## Key Indices You Must Know

| Index | What It Tracks | Constituents | Why It Matters |
|-------|---------------|--------------|----------------|
| Nifty 50 | Top 50 NSE companies by market cap | HDFC, Reliance, TCS, Infosys... | India's primary market benchmark |
| Bank Nifty | Top 12 banking stocks on NSE | HDFC Bank, ICICI, SBI... | Most traded index for options |
| Nifty IT | IT sector stocks | TCS, Infosys, Wipro... | Tracks IT sentiment |
| Sensex | Top 30 BSE stocks | Overlaps Nifty 50 mostly | BSE benchmark |
| Nifty Midcap 100 | Mid-sized companies | — | Growth opportunities |

**Why Bank Nifty is special:** It has the highest volatility among indices, weekly options expiry every Wednesday, and is the most liquid options market in India. Most professional Indian options traders focus here.

---

## Lot Size (Critical for F&O)

In F&O, you cannot buy 1 share. You must buy in **lots**.

| Instrument | Lot Size | Approx Value per Lot |
|------------|----------|----------------------|
| Nifty 50 | 25 units | ~₹60,000 |
| Bank Nifty | 15 units | ~₹55,000 |
| RELIANCE | 250 units | ~₹7,00,000 |
| HDFC Bank | 550 units | ~₹10,00,000 |

> Lot sizes are revised by SEBI/NSE periodically (usually every 6 months). Always verify on nseindia.com before trading.

---

## Taxes on Trading (India 2025–26)

| Type | Tax Rate | Notes |
|------|---------|-------|
| Short-term capital gains (STCG) on equity | 20% | Held < 1 year |
| Long-term capital gains (LTCG) on equity | 12.5% above ₹1.25L | Held > 1 year |
| F&O income | Taxed as **business income** | Slab rate, file ITR-3 |
| Intraday equity | Taxed as **speculative business income** | Slab rate |
| STT (Securities Transaction Tax) | 0.1% on delivery, 0.025% on intraday | Auto-deducted by broker |

> **Programmer note:** Keep a spreadsheet or use tools like Quicko/Zerodha Console to auto-import trades for tax filing. Groww provides a P&L report under Reports section — download it before every ITR filing.

---

## Charges on Groww (2025)

| Charge | Amount |
|--------|--------|
| Brokerage — Delivery | ₹0 (free) |
| Brokerage — Intraday | ₹20 per executed order or 0.05%, whichever is lower |
| Brokerage — F&O | ₹20 per executed order |
| STT — Delivery buy | 0.1% |
| STT — Intraday sell | 0.025% |
| STT — Options sell | 0.0625% on premium |
| Exchange transaction charge | 0.00345% (NSE equity) |
| GST | 18% on brokerage + transaction charge |
| SEBI charges | ₹10 per crore |
| Stamp duty | 0.003% on buy (equity delivery) |

> Always check Groww's brokerage calculator before trading to know your break-even.

---

## Practical Exercise

1. Open Groww → Search "NIFTY 50" → View the index chart
2. Note the current value
3. Search "RELIANCE" → Check its current price, 52-week high/low
4. Go to Groww → Explore → Indices → See what's moving today
5. Visit nseindia.com → Market Data → Indices → Note Nifty and Bank Nifty values
6. Go to nseindia.com → Derivatives → Option Chain → Open Nifty Option Chain (just look, don't trade yet)

You are learning to navigate the ecosystem. Don't trade yet.

---

## Programmer Angle

NSE provides a public data API. You can fetch live and historical data:
- **NSE Data API (unofficial):** `https://www.nseindia.com/api/` (requires session cookies, use `requests` + headers)
- **Groww API:** Not publicly available for retail. Use Fyers or Zerodha Kite API for algo trading (covered in Lesson 39).
- **Yahoo Finance / yfinance:** `pip install yfinance` → `yf.download("RELIANCE.NS", period="1y")` — good for historical data

---

**Next:** [Lesson 02 — Candlesticks Deep Dive](02-candlesticks-deep-dive.md)
