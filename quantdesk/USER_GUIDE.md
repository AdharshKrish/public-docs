# QuantDesk IN — Complete User Guide

Welcome to **QuantDesk IN** — your personal research, charting, screening, and portfolio companion for Indian equities (NSE & BSE), complete with an automatic **Cyclic Portfolio Monitor**, **Screenshot Holdings Import**, a multi-day **AI Equity Trader Desk**, and a safe, paper-only **Shadow Options Lab**.

This guide is written in plain English for investors and traders with **zero software background**.

---

## Table of Contents

1. [What QuantDesk IN Does](#1-what-quantdesk-in-does)
2. [Getting Started, Passkeys & Mobile Setup](#2-getting-started-passkeys--mobile-setup)
3. [Finding Any Stock (Unified NSE + BSE Search)](#3-finding-any-stock-unified-nse--bse-search)
4. [Market Pulse, Breadth & Regime Banner](#4-reading-the-market-regime-banner)
5. [Managing Portfolios, Sanity Checks & Cyclic Monitor](#5-managing-portfolios--the-cyclic-portfolio-monitor)
6. [Watchlist Entry Timing Radar & 1% Risk Sizer](#6-watchlist-entry-timing-radar--1-risk-sizer)
7. [AI Brain & ReAct Trace Explorer](#7-how-the-ai-equity-trader-desk-works-multi-day-lifecycle)
8. [Mastering the Chart Workspace (Glass-Box Overlays)](#8-mastering-the-chart-workspace-web--mobile)
9. [Mover Discovery Funnel, Scanners & Backtest Studio](#9-scanners--on-chart-backtesting)
10. [Auditing the Equity Bot (Paper-Trading Scorecard)](#10-auditing-the-equity-bot-paper-trading-scorecard)
11. [Options Lab Glass-Box & Silent Shadow Simulator](#11-learning-multi-day-options-with-the-silent-shadow-options-lab)
12. [Offline Mode, Instant-Open Sync, Family Accounts & Admin Tools](#12-offline-mode-family-accounts--admin-tools)
13. [Daily 5-Minute Routine, Alerts & Troubleshooting FAQ](#13-daily-5-minute-routine-alerts--troubleshooting-faq)

---

## 1. What QuantDesk IN Does

QuantDesk IN brings five everyday investing tools together under one roof so you don't have to juggle ten apps and spreadsheets:

| Pillar | What It Gives You |
| :--- | :--- |
| **1. Smart Portfolio & Cyclic Monitor** | Tracks all your NSE stocks, BSE stocks, ETFs, and Mutual Funds. Automatically calculates **Stop Loss**, **Target 1 & Target 2**, **Add-on-Dip Zones**, a **Cycle Score (`0–100`)**, Risk:Reward, and **Indian post-tax profit previews** (STCG vs. LTCG + STT) — with zero blank fields. |
| **2. TradingView-Style Charting** | Fast multi-pane charts (`1H`, `1D`, `1W`) on both desktop and phone, with **NSE Delivery %** overlaid beside Volume, indicators, drawings, price alerts, and one-click backtests. |
| **3. Indian Market Intelligence** | Official end-of-day NSE Bhavcopy delivery data, Bulk & Block deals, Nifty 50 / India VIX / FII-DII Market Regime tracking, and BSE corporate filings (order wins, earnings, red flags) summarized in plain English. |
| **4. Multi-Day AI Equity Trader Desk** | Instead of chasing one-day spikes, the AI spots promising stocks, **watches them across multiple trading days**, checks filings and past lessons, issues clear `BUY NOW` / `HOLD` / `BOOK PROFIT` / `EXIT / SELL` views, and grades itself honestly on a paper-trading scorecard. |
| **5. Silent Shadow Options Lab** | A strictly **paper-only sandbox** for learning how multi-day Indian options behave (time decay, volatility, spreads vs. naked buying) with **zero real-money risk and zero urgent alerts**. |

> **Golden Rule:** QuantDesk IN **never** asks AI to guess numbers or do math. Every price, percentage, indicator, trailing stop, profit target, tax estimate, charge, and option Greek is calculated by exact math formulas.

---

## 2. Getting Started, Passkeys & Mobile Setup

### Accepting Your Invite & Creating a Passkey (Recommended)

QuantDesk IN is **passwordless-first** — you sign in with your phone's fingerprint, Face ID, or laptop security key instead of memorizing passwords:

1. Your admin creates your account and sends you a **one-time setup link** by email (or shares a QR code / copyable link).
2. Open the link on your phone or browser and tap **Set Up Passkey**.
3. Approve your device's Fingerprint / Face ID / Windows Hello prompt.
4. Once your first passkey is saved, **password login automatically locks off** for extra safety (if you ever use an older device without passkey support, your admin can grant a fallback exception).

*First-time accounts created with a temporary password can log in once with that password, and QuantDesk immediately guides you to enroll your passkey.*

### Signing Into the Web App

1. Open your QuantDesk Web address (for example `https://quant.kanini.online`).
2. Complete the Cloudflare Access prompt if asked, and pass the quick bot-check on the login screen.
3. Tap **Sign in with Passkey** (or enter your email/username if your account has password fallback enabled).
4. Press **`/`** or **`⌘K`** (or tap the magnifying glass on phone web) at any time to jump to any stock.

### Installing & Pairing the Android App (`v1.3.0`)

1. Sign into the Web app on your phone browser, open the **Account Menu** (top right) → **Download Android App**, and install `QuantDesk-IN.apk`.
2. **Easiest sign-in (1-Scan QR Pairing):** On your laptop Web app, open **Account Menu → Pair Mobile App (QR)**, then tap **Scan QR** on your phone's login screen. That pre-fills your server address and connection settings automatically.
3. Sign in with your **Passkey** (native Android Fingerprint / Face Unlock), and enable **Biometric App Lock** in Settings so your app even opens smoothly in Airplane Mode.
4. **Automatic App Updates:** UI improvements arrive silently over the air (OTA) the next time you open the app — no need to manually reinstall APKs for regular updates.

### Setting Up Phone Alerts (Direct Push + Optional `ntfy`)

QuantDesk IN supports **native Android push notifications** directly out of the box (no extra app needed!). You can also optionally connect **ntfy** if you prefer.

1. Open **Settings → Notifications** (Web or Mobile).
2. On Android, allow notifications when prompted — QuantDesk automatically creates **4 separate alert channels** so urgent alerts never get buried:

| Alert Channel | Urgency / Sound | What Arrives Here |
| :--- | :--- | :--- |
| **`URGENT_TRADES`** | Loud / Urgent | High-conviction AI `BUY` / `STRONG BUY` ideas, **Portfolio Stop Hit / Near Stop / Book Profit** signals, Price Alerts, and `CRITICAL` red-flag filings. |
| **`MOVERS_SCANNER`** | Normal | Post-market movers digest, delivery surges, 52-week breakouts, **Add on Dip** opportunities, and AI watch-pipeline summary. |
| **`INTEL_FILINGS`** | Quiet | Quarterly results, annual reports, smaller order wins, and market filings. |
| **`OPS_SYSTEM`** | Quiet | 8:45 AM broker login reminders, EOD sync status, backup health warnings, and the Sunday weekly scorecard digest (including a quiet Shadow Options summary). |

3. Toggle any channel on/off and tap **Send Test Alert** to confirm your phone rings.
4. **One-tap deep linking:** Tapping a stock alert opens **QuantDesk IN straight on that stock's chart**.

---

## 3. Finding Any Stock (Unified NSE + BSE Search)

Every search bar — **Global Search** (`/` or `⌘K`), **Chart Search**, **Add/Edit Holding**, **Screenshot Import**, and **Mobile Search** (even offline!) — understands all of these at once:

- **NSE Symbol:** e.g., `JPL`, `RELIANCE`, `TCS`, `HDFCBANK`
- **BSE 6-Digit Scrip Code:** e.g., `545004`, `500325`
- **BSE Scrip ID:** e.g., `RELIANCE`
- **Company Name (NSE or BSE):** e.g., `Jio Platforms`, `Varun Beverages`
- **ISIN Code:** e.g., `INE0BJO01010`
- **Sector / Industry:** e.g., `Technology`, `Financial Services`

Every result clearly displays the **NSE Symbol**, **`BSE: <code>`** badge (when available), **Full Company Name**, and **Sector**, so similarly named sister companies — like **`Jio Platforms Limited` (`JPL` · `BSE 545004`)** and **`Jio Financial Services` (`JIOFIN` · `BSE 543940`)** — are unmistakably distinct.

---

## 4. Reading the Market Regime Banner

You will always see a colored **Market Regime Pill** in the top navigation bar (Web), inside the Portfolio Action Strip, and on the **Pulse** tab (Mobile). It tells you the health of the Indian market at a glance:

| Badge Color | State | Plain-English Meaning | What It Checks |
| :--- | :--- | :--- | :--- |
| **Green** | **`BULL_RISK_ON`** | Healthy uptrend — breakouts and swing setups tend to follow through. | Nifty 50 is **above both** its 50-day and 200-day moving averages, and India VIX is below `18` (or unavailable). |
| **Amber** | **`NEUTRAL_CHOPPY`** | Sideways or mixed market — be selective, size smaller, wait for clean pullbacks. | Neither strictly bullish nor strictly bearish. |
| **Red** | **`BEAR_RISK_OFF`** | Defensive / stress market — protecting capital comes first. | Nifty 50 is **below** its 200-day moving average, **OR** India VIX is `22+`, **OR** 5-day breadth (`A/D < 0.7`) and 5-day FII+DII flow (`< -₹5,000 Cr`) are both weak. |

**Automatic safety brake:** In **`BEAR_RISK_OFF`**, QuantDesk automatically tightens portfolio trailing stops and downgrades new short-term **`SWING` BUY** ideas from the AI to **`HOLD` / `WATCHING`**.

### Market Pulse Home Page (`/pulse` on Web, **Pulse** Tab on Mobile)
Opening QuantDesk lands you directly on **Market Pulse**, a plain-English health check of the entire Indian market:
- **Regime Gauge & Active Multipliers:** Shows Nifty 50, India VIX, the trailing 30-day VIX sparkline, and the exact stop/target multipliers active right now (e.g., `3.0× ATR Stop · 2.4σ Target` in calm bull trends).
- **Market Breadth Bar:** Displays Advances vs. Declines, A/D Ratio, **`% > 20/50/200-DMA`**, **52-Week Highs vs. Lows**, average Market Cycle Score, and a tone badge (`Broad Rally`, `Selective`, `Narrowing`, or `Oversold Washout`).
- **Sector Rotation Heatmap (`1D` / `1W` / `1M`):** Color-coded tiles for every active sector showing average return, stock count, Delivery % spike, and top gainer. Tap any sector to jump straight to discovery setups.
- **Data Sync Observatory:** A live 4-node strip showing your full data chain (`NSE/BSE Feed → TimescaleDB → cdn.kanini.online → Local Offline App`), including your phone's local SQLite bar count and storage tier.

---

## 5. Managing Portfolios & the Cyclic Portfolio Monitor

Open **Portfolio** (Web or Mobile) to see your total value, P&L, sector allocation bars, stop-loss coverage, and **automatic quantitative guidance for every holding**.

### Ways to Add Your Holdings

1. **Import from Screenshot (Web & Mobile):**
   - Upload a screenshot (including **long scrolling screenshots**) from Zerodha Console/Kite, Groww, Paytm Money, or IndMoney.
   - QuantDesk reads every row (including stocks, ETFs, and **Mutual Funds**), matches them strictly against NSE + BSE masters, and warns you clearly if any row looks ambiguous (`Needs Review` — click one of the suggested stock chips to pick the exact company).
   - **Never silently drops sister companies or Mutual Funds:** QuantDesk refuses to guess a lookalike company (e.g., it will never map *"Jio Platforms Limited"* to *Jio Financial Services*). Any unmatched Mutual Fund or BSE-only stock displays a clear amber banner showing its rupee value, with **"Save as Custom / MF"** switched **ON** by default so your invested total matches your broker screenshot!
2. **Import CSV (Web & Mobile):** Auto-detects **Zerodha Console**, **Groww**, and **CDSL / Generic** CSV files.
3. **Sync Connected Brokers:** Link **Zerodha Kite Personal** or **Paytm Money** in **Settings → Broker Connections** (encrypted securely per user). Daily tokens expire each morning — QuantDesk sends a quiet **8:45 AM** reminder to refresh.
4. **Add Manual Holding:** Tap **+ Add Holding**, search by NSE/BSE/Name/ISIN, and enter quantity, average buy price, optional buy date, stop loss, target, and notes.

### Editing Any Holding Manually (Full Edit)

Tap the **Edit** pencil icon on any holding row/card (or inside the Breakdown Drawer/Sheet) to edit **every detail**:
- **Change Stock / Symbol:** Pick the exact NSE/BSE stock if a past import mapped the wrong ticker. Changing to a stock you already own automatically asks if you want to **Merge** (combining quantities and recalculating weighted average price).
- **Quantity & Average Buy Price (₹)**
- **Buy Date** (used to check whether your sale qualifies for lower `LTCG` tax vs. `STCG`)
- **Stop Loss & Target Price** (leave blank for **Auto**, enter a number for **Manual**, or tap **Reset to Auto** anytime)
- **Notes**

*(Delegated family/team accounts with `Read-only` permission see the Edit buttons disabled cleanly.)*

### Understanding the Cyclic Portfolio Monitor (Zero Blank Fields!)

Every holding automatically gets computed levels right on the Portfolio page — updated nightly after market close or anytime you tap **Recalculate**:

- **Action Command Strip (Top):** Shows Market Regime + India VIX, your Portfolio **Average Cycle Score (`0–100`)**, **Bookable Profit at Target 1 (₹)**, **Recalculate** button, sort menu (`Urgency`, `Cycle Score`, `P&L %`, `Weight %`), and one-tap filter pills (`All`, `Book Profit`, `Add on Dip`, `Stop Alerts`, `Weakness`, `Hold`).
- **Action Signal Pills:**
  - **`STOP HIT`** *(Red)* — Price closed at or below your Stop Loss. Review exit immediately.
  - **`NEAR STOP`** *(Amber)* — Within 3% of your Stop Loss. Watch closely.
  - **`BOOK 40%`** *(Green)* — Reached Target 2 or highly overextended (`Cycle >= 78`) with strong gains.
  - **`BOOK 25%`** *(Mint)* — Reached Target 1 or stretched (`Cycle >= 70`) with `>= 8%` profit.
  - **`ADD DIP`** *(Cyan)* — Pulled back into the accumulation zone while its long-term uptrend is **still healthy** (and position weight is under `15%`).
  - **`WEAKNESS`** *(Orange)* — Looks oversold, **but** long-term trend is broken — QuantDesk refuses to suggest averaging down into a falling knife.
  - **`HOLD`** *(Slate)* — Core position intact; keep holding.
- **Visual Price Range Ladder:** A compact bar on every row showing **SL** (red) → **ADD zone** (cyan band) → **Current Price** (glowing dot) → **T1** (green) → **T2** (gold) at a glance.
- **Cycle Score Bar (`0–100`):** Tells you whether a stock is cheap/oversold (`0–25 Deep Value`, `26–40 Accumulation`), normal (`41–65 Fair Value`), or heated (`66–78 Stretched`, `79–100 Overextended`).
- **`Auto` vs. `Manual` Badges:** QuantDesk tracks an automatic trailing stop that ratchets **up** as the stock climbs (and automatically resets if a stock split happens). Enter your own stop or target anytime to override it — the badge switches to **`Manual`**, while the reference `Auto` value stays visible underneath.

### Deep Quantitative Breakdown (Tap Any Holding)

Tapping any holding opens a detailed panel (Drawer on Web / Bottom Sheet on Mobile) showing:
- **Recommended Action & Suggested Share Quantity**
- **Indian Net Profit Preview (2026 Rates):** Shows Gross Gain, estimated **0.1% STT + ₹16 charges**, **STCG (`20.8%`) vs. LTCG (`13.0%` after 365 days)** tax estimate, and your **estimated net cash profit** (with a reminder about the ₹1.25L annual LTCG exemption).
- **Technical & Cycle Metrics Grid:** `RSI(14)`, `Z-Score (20 & 50)`, `Bollinger %B`, `ATR(14)`, `20/50/200-DMA`, `52W Range %`, `5D vs 20D Delivery %`, `Peak Close Tracked`, and `Regime Profile`.
- **Transparent "Calculation Breakdown":** Shows the exact live numbers plugged into every formula (Stop Loss, Target 1, Target 2, Add-More Zone, and Cycle Score) plus plain-English bullets explaining *why* that signal fired.
- **One-Tap Chart & Deep AI Check:** Jump directly to the stock's chart with its levels.

### Post-Import Holding Sanity Check (Catching Wrong Tickers Automatically)
After importing a screenshot or CSV (or anytime you tap **Sanity Check** on Portfolio), QuantDesk compares every holding's buy price against its historical 52-week and all-time trading range — without false alarms on genuine multibaggers, stock splits, or new IPOs.
- If a holding looks mismatched (for example, a ₹1,200 stock accidentally mapped to a ₹250 lookalike), QuantDesk highlights it in a warning banner with **1-click candidate replacement chips** ranked by company name **and** price match.
- **QuantDesk never silently changes your holdings** — you decide whether to apply a replacement or dismiss the flag.

### Watchlist Entry Timing Radar & 1% Risk Position Sizer
Switch to **Portfolio → Watchlist Radar** (Web or Mobile) to get the same clear quantitative guidance *before* you buy:
- **Archetype Badge & Buy-Zone Ladder:** Shows whether a stock behaves like a **Compounder**, **Cyclic**, **Momentum Breakout**, or **Structurally Weak** stock, alongside its ideal **Buy Zone**, **Deep Value**, **Suggested Stop**, and **Target 1**.
- **4-Point Entry Checklist:** Color-coded dots show at a glance whether Trend, Pullback/Cycle, Volume/Delivery, and Risk:Reward are aligned.
- **Interactive 1% Risk Position Sizer:** Choose your capital (₹) and risk per trade (`0.5%`, `1%`, `1.5%`, `2%`) to see exact recommended share count and rupee allocation — automatically capped at **15% single-stock weight** to protect diversification.
- **1-Click Mark Purchased → Portfolio:** When you buy a watched stock, tap **Buy** to record it straight into your holdings (automatically merging with weighted-average price if you already own shares) and inspect every formula inside **Show Math**.

### Sector Allocation & Cap Warning (`> 25%`)

Every holding now resolves to a clean canonical sector (including ETFs, Mutual Funds, and newly listed stocks). An amber banner warns you whenever a single sector exceeds **25%** of your portfolio value.

---

## 6. How the AI Equity Trader Desk Works (Multi-Day Lifecycle)

Most alert bots blindly shout "BUY!" after a single green candle. QuantDesk's **AI Trader Desk** behaves like a patient human trader across **multiple days**:

1. **`SPOTTED` → `WATCHING`:** Each evening after market close, scanners flag liquid leaders from `Top Movers`, `Delivery Surge`, and `52W Breakout` into the **AI Watch Pipeline**.
2. **Multi-Day Observation:** Checks whether price holds up, **Delivery %** stays strong, RVOL confirms the move, and filings show no red flags. Fading ideas move to **`DISCARDED`** after 10 sessions; clean setups upgrade to **`BUY_NOW`**.
3. **`BUY_NOW` → `HOLDING`:** On high-conviction `BUY` / `STRONG_BUY` ideas (`>= 70%` confidence), QuantDesk logs a **virtual paper trade** and pushes an **`URGENT_TRADES`** alert.
4. **`BOOK_PROFIT`:** When an objective **Overpriced / Stretch Score (`0–100`)** crosses **`65`**, the AI evaluates trimming profits.
5. **`EXIT_SELL` & Post-Mortem (`CLOSED`):** If a stop breaks or a red-flag filing invalidates the thesis, the trade closes and the AI records a short **2–3 sentence lesson** in long-term memory so it learns from every outcome.

### Reading the AI Research Dossier
- **Thesis Tab:** Action badge, Horizon (`SWING` / `POSITIONAL` / `LONG_TERM`), Confidence %, Entry / Stop / Targets, **Position Size Calculator** (enter your capital and max risk %), Bull/Bear cases, Invalidation Triggers, and **Run Deep AI Analysis**.
- **Fundamentals Tab:** Valuation band, P/E vs. 5-year median & Z-score, PEG, ROE, ROCE, D/E, OPM, YoY growth, Free Cash Flow, Promoter Holding %, and Pledge %.
- **Filings & News Tab:** BSE corporate announcements and headlines with category tags (`ORDER_WIN`, `EARNINGS`, `RESIGNATION_RED_FLAG`), severity, `order_pct_of_mcap`, PDF links, and **Extract with AI**.
- **Agent Trace Tab & AI Brain (`/ai-brain` on Web, Scanner → AI Pipe on Mobile):** Open **AI Brain** to view the 5-stage visual Kanban pipeline (**Discovered → Quant Pre-Screen → AI Researching → Buy / Watch Verdict → Rejected**), queue any stock in 1 click, and click any card to inspect its **Visual ReAct Trace Explorer**:
  - **Bull vs. Bear Scorecard:** Dual opposing bar comparing Bull Catalysts vs. Bear Risks.
  - **Step-by-Step ReAct Timeline:** Every thought, tool input/output, and latency.
  - **BSE PDF RAG Citations:** Highlighted filing excerpts with source, date, and page badge.
  - **Model Telemetry Badge:** Exact model name, token count, and runtime latency.

---

## 7. Mastering the Chart Workspace (Web & Mobile)

- **Timeframes:** **`1H`** (intraday hourly), **`1D`** (daily swing), and **`1W`** (weekly long-term). Toggle **`HA`** on Web for Heikin-Ashi candles.
- **Overlays:** `EMA 9/20/50/200`, `SMA 200`, `BB` (Bollinger Bands), `Supertrend`, `VWAP` (`1H`), `S/R` (auto Support & Resistance), and **`AI Lines`** (active AI thesis & stop/target levels).
- **Sub-Panes:** **Vol + Delivery %** (default ON), **RSI(14)** (default ON), **MACD**, **ATR**, and **RS vs. Nifty 50**.
- **Markers:** Toggle **AI Signals**, **Filings**, **Candle Patterns**, and **Backtest Trades**.
- **Drawings & Price Alerts (Web):** Place horizontal lines, trendlines, Fibonacci retracements, measure bars, or set **`ABOVE` / `BELOW` Price Alerts** checked every 10 minutes during market hours (saved per user).
- **Glass-Box Archetype & Chart Overlays (Web & Mobile):** Every chart classifies the stock into **`COMPOUNDER`**, **`CYCLIC`**, **`MOMENTUM_BREAKOUT`**, or **`STRUCTURAL_WEAK`** with a **Show Math** breakdown and strategy playbook. Toggle visual overlays directly on the chart: shaded **Add-More / T1 / T2 Zone Bands**, ratcheting **Trailing Stop staircase**, **Cycle Score (`0–100`)**, **Delivery % vs. 20D avg**, and **Buy / Add / Trim / Stop** markers (all working offline on Mobile).
- **Auto History Backfill:** Opening a newly added stock with sparse history automatically fetches its full daily price history in the background.

*(Charts powered by TradingView Lightweight Charts (Apache-2.0); license attribution is shown in Settings so the chart canvas stays completely uncluttered.)*

---

## 8. Scanners & On-Chart Backtesting

QuantDesk automatically filters out penny stocks (`< ₹20`), low-liquidity names (`< ₹5 Cr` 20-day average turnover), and circuit-locked stocks.

| Scanner Tab | What It Finds |
| :--- | :--- |
| **Discovery Funnel** *(Default)* | 4 persistent presets (`Cyclic Pullback`, `Compounder Dip`, `Delivery Breakout`, `High RS Movers`) showing the live filter funnel (`Universe → Liquidity → Trend → Trigger`), **Rule Match Pills**, **Near-Misses** (stocks 1 rule away with exact numeric gap), **Scan History** replay, and 1-click **+ Watchlist**. |
| **Top Movers** | Liquid gainers/losers over `1D`, `1W`, or `1M` with RVOL and Delivery %. |
| **Delivery Surge** | Stocks up `>= 3%` with `RVOL >= 2.0` and heavy delivery (`>= 55%` or `>= 1.4×` 20D avg). |
| **52W Breakout** | Leaders within `3%` of their 52-week high with aligned EMAs and healthy RSI (`55–78`). |
| **Quality Pullback** | Strong stocks above `SMA200` pulled back to `RSI <= 32`. |
| **Value Compounder** | Historically cheap (`pe_zscore <= -0.5`), growing, high ROCE, low pledge. |
| **Bulk & Block Deals** | Recent institutional bulk & block transactions. |
| **AI Watch Pipeline** | Multi-day lifecycle board with days watched, move %, Overpriced Score, and **Evaluate Now**. |

**Backtest & What-If Studio (`/backtest` on Web, Chart → Backtest → What-If Studio on Mobile):** Compare **Cyclic Partial + Chandelier** (trim 25% into stretched rallies while trailing the core), **Trend Chandelier**, **SMA 20/50 Crossover**, or **RSI Mean Reversion** side-by-side against **Buy & Hold**. View the **Equity Curve**, **Underwater Drawdown Chart**, itemized **2026 Indian Delivery Friction Breakdown** (`0.1%` STT buy/sell, `0.015%` stamp duty, NSE/SEBI/GST, `₹15.93` DP charge, `20.8%` STCG vs. `13.0%` LTCG), and the full **Trade-by-Trade Ledger**.

**On-Chart Backtesting:** Pick **`EMA_CROSS`**, **`RSI_PULLBACK`**, **`SUPERTREND_FOLLOW`**, or **`BREAKOUT_52W`**, click **Run Backtest**, and compare Total Return, CAGR, **Nifty 50 Benchmark**, **Alpha**, Win Rate, Profit Factor, Max Drawdown, and realistic **Indian delivery charges**. Signals always execute on the **next bar's open** (no peeking ahead).

---

## 9. Auditing the Equity Bot (Paper-Trading Scorecard)

Track the AI's honest hypothetical performance on **Scorecard** (Web & Mobile) after Indian delivery charges:
- **Win Rate %**, **Profit Factor**, **Expectancy %**, **Max Drawdown %**, and **Avg Alpha vs. Nifty 50 %**
- **Horizon Breakdown** (`SWING`, `POSITIONAL`, `LONG_TERM`)
- **Manual Close** button on any open trade to lock mark-to-market results and trigger a post-mortem lesson.

---

## 10. Learning Multi-Day Options with the Silent Shadow Options Lab

> **Safety Promise:** The **Shadow Options Lab** runs strictly in **`SILENT_SHADOW_ONLY`** paper mode — virtual money only, zero urgent alerts, never a real-money trade suggestion.

- Open **Options Lab** (Web) or the **Options Lab** button inside **Scorecard** (Mobile).
- Uses free official NSE F&O daily data with dynamic lot sizes (e.g., `NIFTY = 65`, `BANKNIFTY = 30`), entering contracts with **`10–35` days to expiry** and **auto-exiting at `DTE <= 2` trading days**.
- Applies realistic **Budget 2026 Indian F&O charges** (`0.15%` STT on sell/exercise legs, `₹20` flat brokerage/leg/side, fees + `18%` GST, `0.50%` slippage).
- Pairs **Naked Buying** (`LONG_CALL` / `LONG_PUT`) vs. **Defined-Risk Spreads** (`BULL_CALL_SPREAD` / `BEAR_PUT_SPREAD`) and **`IRON_CONDOR`** in calm high-IV markets so you can watch how time decay (**Theta Drag**) impacts real outcomes.
- Includes a full **Glass-Box Options Lab** (`OI Wall` | `Payoff` | `Shadow Trades`):
  - **OI Wall & Max Pain Chart:** Mirrored Call OI vs. Put OI bars by strike highlighting **ATM**, **Call Wall**, **Put Wall**, **Max Pain**, **PCR (OI)**, and **ATM IV & Percentile**.
  - **Interactive Expiry + T+0 Payoff Builder:** 1-click presets (**Bull Call**, **Bear Put**, **Iron Condor**, **Short Strangle**, **Long Straddle**) with editable legs, plotting **Expiry P&L** (solid) overlaid with **T+0 Black-Scholes curve** (dashed cyan), breakevens, Probability of Profit (`PoP %`), Max Profit/Loss, and live **Greeks** (`Δ`, `Γ`, `Θ/day`, `Vega`).
  - **Shadow Expectancy Board:** Tracks cumulative simulated P&L, Win Rate, Profit Factor, Expectancy (₹), Max Drawdown, and every paired shadow trade.

---

## 11. Offline Mode, Family Accounts & Admin Tools

### Offline-First Mobile App (Instant-Open & Airplane Mode Ready!)
Your phone keeps a compact local copy of your **holdings**, **Cyclic Monitor signals/formulas**, **Market Pulse snapshot**, **Discovery Funnels**, **watchlists & Radar**, **drawings**, **AI dossiers**, **Scanners**, **Options chains**, and **price history** (with **6 configurable storage tiers** in **Settings → Offline Storage**, accelerated by fast CDN downloads and background sync on Android).
- **Instant-Open with Zero Prominent Startup Spinner:** Every screen paints your cached local data immediately on frame 1. Background delta sync and silent OTA checks wait until after launch and show only an **ultra-thin, translucent top hairline shimmer** (never a giant spinning circle). Pulling down manually still shows the normal refresh gesture.
- **Seamless Resume:** Minimizing and returning to the app keeps you right where you left off — biometric unlock runs **only on true cold launches**, never every time you switch apps.
- Edits made offline queue safely in an outbox and sync when you reconnect.
- When offline, a tiny muted corner dot shows `Offline` (or `Offline · N` pending edits).

### Family / Team Accounts & Delegated Portfolios
QuantDesk supports **3 account roles**:
- **`member`:** Full access to your own portfolio, watchlists, drawings, alerts, and edits.
- **`operator`:** Can manage your own portfolio **plus** any family/client portfolio explicitly shared with you (`read` = view-only; `manage` = full edits including symbol, qty, avg price, stops, targets, and imports). Switch accounts anytime using the **Portfolio Scope Switcher** pill.
- **`admin`:** Full system access and management across all accounts.

*Note: Delegated portfolios stay live-only on mobile and are never mixed into your offline device cache.*

### Admin & Ops Control Center (Top of Settings)
Admins see **Admin & Ops** promoted right to the **top of Settings** (Web & Mobile) with 5 tabs:
- **Users:** Create invite-only accounts, send plain-text passkey setup emails, copy QR/invite links, edit email/username/role safely (without breaking existing passkeys!), toggle password-fallback/exemptions, revoke active sessions, or deactivate/delete accounts (with built-in anti-lockout guards).
- **Delegations:** Grant or revoke `operator → target user` (`read` / `manage`) portfolio access.
- **Ops & Jobs:** Live service status, **11 scheduled jobs** with 1-tap **Run Now**, CDN pack/snapshot publishers, and backup/storage health.
- **Audit Log:** Complete history of logins, invites, passkey events, and delegated portfolio edits (`before` / `after` diffs).
- **Diagnostics:** One-tap health checks across Postgres, `agy-gateway`, SMTP email, FCM push, and CDN.

### Independent Status Page (`status.kanini.online`)
Check **`https://status.kanini.online`** from any phone or browser anytime — it runs off-box in Cloudflare's cloud, so you can see live uptime, response latency, and missed scheduled jobs **even if your home server is offline**.

---

## 12. Daily 5-Minute Routine, Alerts & Troubleshooting FAQ

### Suggested Daily Routine (IST)
1. **8:45 AM (Before Open):** If you receive a quiet broker reminder, refresh your Zerodha / Paytm Money daily token.
2. **9:15 AM – 3:30 PM (Market Hours):** Only watch for loud **`URGENT_TRADES`** pings (high-conviction ideas, stop-loss hits, price alerts, or critical filings).
3. **7:00–7:30 PM (After EOD Sync):** Review your updated **Cyclic Portfolio Monitor** action strip (`Book Profit` / `Add on Dip` / `Stop Alerts`) and the **AI Watch Pipeline** digest.
4. **Sunday 8:00 PM:** Read your weekly scorecard digest covering Equity Bot win rate, Alpha vs. Nifty 50, and the quiet Shadow Options summary.

### Troubleshooting FAQ

- **I didn't receive my Passkey invite email.**
  Check your Spam/Junk folder for a plain-text message with subject containing `Account setup link`. Your admin can also resend it or copy the 1-time setup link / QR code directly from **Admin & Ops → Users**.
- **My screenshot import shows fewer total rupees than my broker app.**
  Look for the amber banner in the import preview showing unmatched rows (typically Mutual Funds or BSE-only stocks). Leave **"Save as Custom / MF"** checked ON so every rupee is saved accurately, and click any candidate chip on rows marked `Needs Review`.
- **A holding shows a wrong company or wrong Avg Buy Price.**
  Tap the **Edit** pencil icon on that holding row (or inside its breakdown panel), search by NSE symbol, BSE 6-digit code, or company name, select the right stock, adjust Qty/Avg Price, and save. Your P&L, sector, and Cyclic Monitor recalculate immediately.
- **I didn't get a push notification on Android.**
  Open **Settings → Notifications**, verify the category toggle is ON, tap **Send Test Alert**, and confirm Android hasn't blocked QuantDesk IN notifications or put it in deep battery sleep.
- **Zerodha sync says my token expired / `400`.**
  SEBI/Zerodha tokens reset daily. Reconnect in **Settings → Broker Connections**.
- **Backups & Emergency Recovery:**
  Your accounts, holdings, watchlists, drawings, AI theses, and memories are automatically encrypted and backed up to Cloudflare R2 every **5 minutes** whenever anything changes (with Vault backed up separately every 15 min). See Disaster Recovery Runbook (`docs/DISASTER_RECOVERY.md` in the QuantDesk IN repository) for the offline checklist.
