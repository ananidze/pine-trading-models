# 📈 Pine Script Trading Models

This project contains custom TradingView indicators built with Pine Script v6. They are designed to help you spot key market structures like sessions, liquidity, and order blocks, and include a backtest strategy for the ICT entry model.

## 🚀 How to Use These Scripts

1. Open [TradingView](https://www.tradingview.com/).
2. Open any chart.
3. At the bottom of the screen, click on the **Pine Editor** tab.
4. Copy the code from the `.pine` files in this folder and paste it into the Pine Editor.
5. Click **Add to Chart** in the top right corner of the Pine Editor.

---

## 📂 Included Scripts

### 1. Sessions & Order Blocks (`sessions-ob.pine`)
An all-in-one indicator that shows where the market is trading during the day (Tokyo, London, New York, Sydney), plus order blocks, fair value gaps, liquidity and an ICT entry model.

**What it does:**
- Highlights the **Asian, London, New York and Sydney** sessions. Each session uses its own market timezone, so daylight saving time is handled automatically.
- Draws **Bullish and Bearish Order Blocks**. By default only order blocks followed by a strong displacement candle are kept. On symbols without volume, candle range is used instead.
- Draws **Fair Value Gaps** (optionally only those created by a displacement candle).
- Marks **Buy-Side (BSL) and Sell-Side (SSL) Liquidity**. Matching swings become **Equal Highs / Equal Lows**. A level is a *sweep* only when price wicks beyond it and closes back; a close beyond it is a *break*.
- Shows **Premium / Discount** of the current dealing range.
- Runs the **ICT Entry Model** (see below) with a status panel and alerts.

Every detector always runs; the "Show …" options only hide drawings, so hiding a layer never changes the signals.

**ICT Entry Model — the 4 steps (bullish; bearish is the mirror image):**
1. **Sweep** — price takes a sell-side liquidity level and closes back above it, inside a killzone (London 02:00–05:00 or NY AM 07:00–10:00 New York time) and in Discount.
2. **Displacement** — a strong bullish candle (body ≥ 1.5 × ATR).
3. **Market Structure Shift** — a close above the last swing high before the sweep.
4. **Retrace** — the newest FVG (or the order block) of that move is armed as the entry zone. Entry, stop (beyond the sweep low) and target (the nearest buy-side liquidity, at least 2R away) are drawn.

The setup is cancelled if price trades back through the sweep low or the setup window expires.

### 2. ICT Entry Model — Backtest (`ict-strategy.pine`)
A strategy version of the ICT model above, so you can measure whether it actually works on your market and timeframe.

- Places a **limit order** at the entry zone when a setup is armed, with the stop and target attached.
- Sizes positions by **risk % of equity** (or a fixed quantity).
- Lets you switch each filter (Premium/Discount, killzones, higher-timeframe bias) on and off to see what each one adds.
- Shows trades, win rate, profit factor and average trade in a panel; full results are in the **Strategy Tester** tab.
- **Set up for MNQ / MES by default:**
  - **Flat at Session End (NY)** is on: the trade is closed and setups are cancelled at 16:00 New York time. The indicator's matching **Cancel at Session End** option is on too.
  - Commission is $0.62 per contract per side, with 1 tick of slippage. Change both to your broker's numbers under *Settings → Properties*.
  - Position size is rounded down to whole contracts (minimum 1, at most **Max Contracts**). Margin is not simulated for futures.
- **For crypto or other 24/7 markets:** turn off Flat at Session End and set commission to a percentage. Holding trades longer did better on crypto in testing.

> Set realistic commission and slippage for your instrument under *Settings → Properties* before trusting the results.

### 3. Liquidity Model (`liquidity-model.pine`)
This indicator focuses on "Liquidity" — the areas where lots of stop losses are resting. The market often acts like a magnet to these areas before reversing.

**What it does:**
- Finds **Liquidity Pools** (old highs and lows where stop losses are clustered).
- Detects **Liquidity Sweeps** (when the price pokes into a liquidity pool and immediately rejects).
- Uses a **higher-timeframe trend filter** that does not repaint, and **session filters** that follow daylight saving time.
- Gives a **Long / Short signal** with a stop beyond the swept pool and a target at a fixed R multiple.
- Tracks how past signals ended (target or stop first) and shows wins, losses and win rate in the dashboard.

**Simple Trade Example:**
- *The indicator marks an old "Equal Highs" liquidity pool above the current price.*
- *Price spikes up, breaks the high, but closes back down immediately (a sweep).*
- *This tells you buyers are trapped, making it a potential setup to sell short.*

---

## 🔁 Keeping the model in sync

`ict-strategy.pine` contains a copy of the detection logic from `sessions-ob.pine` (Pine scripts cannot share code without publishing a library). When you change how sweeps, FVGs, displacement or the ICT steps work in one file, make the same change in the other.
