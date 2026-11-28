---
name: a-stock-analysis
description: Analyze Chinese A-share equities (Shanghai, Shenzhen, and Beijing Stock Exchanges), including real-time quotes, intraday volume distribution, main-force inflow/outflow signals, limit-up/limit-down order books, and portfolio P&L tracking. Use when querying A-share market data or analyzing Chinese equity intraday volume; do not trigger for US/global stocks or regulated investment advice.
---

# Chinese A-Share Analysis

Fetch and analyze Chinese A-share (SSE, SZSE, BSE) equity quotes, intraday minute-level volume distribution, and portfolio profit/loss metrics.

## Inspect First

Before running analysis or building scripts, check:

- Valid 6-digit A-share ticker conventions:
  - **Shanghai (SSE):** starts with `6` (e.g., `600519` -> `sh600519`)
  - **Shenzhen (SZSE):** starts with `0` or `3` (e.g., `000001`, `300750` -> `sz...`)
  - **Beijing (BSE):** starts with `8` or `4` (`bj...`)
- Available data tooling/libraries (`akshare`, `efinance`, `httpx`/`requests` against public quote endpoints such as Sina Finance `hq.sinajs.cn` or Eastmoney push APIs)
- Local portfolio data path configured by the user's project (never hardcode user-specific tool paths)

## Core Analysis Workflow

1. **Quote & Session Context:** Retrieve open, high, low, previous close, current price, turnover rate, volume, and turnover amount. Clearly note whether data reflects live trading hours (`09:30–11:30`, `13:00–15:00` CST) or post-close settlement.
2. **Intraday Volume Distribution:** Bucket minute-level volume across the four A-share trading windows:
   - **Morning Open (09:30–10:00):** Elevated share (e.g., > 30% of daily volume) indicates strong opening accumulation or heavy early distribution depending on price action.
   - **Morning Mid (10:00–11:30)** & **Afternoon Mid (13:00–14:30):** Baseline intraday liquidity.
   - **Closing 30 Minutes (14:30–15:00):** Elevated share (e.g., > 25%) signals late-session institutional positioning or closing-auction momentum.
3. **Price-Volume & Limit Board Signals:** Identify top high-volume 1-minute bars, limit-up / limit-down (`涨停` / `跌停`) lock-in status, and bid/ask queue pressure.
4. **Portfolio Tracking & Disclaimers:** Compute cost basis, unrealized P&L, and position weights from user-provided holdings. Present analytical metrics objectively; never frame outputs as regulated financial advice.

## Verification Checklist

- [ ] Ticker exchange prefix (`sh`/`sz`/`bj`) verified against the 6-digit code
- [ ] Market timestamps and delayed/closed-session status stated explicitly
- [ ] Volume percentages across intraday windows sum consistently and match reported daily volume
- [ ] Portfolio file kept within workspace/user-approved location (no hardcoded external directories)

## Reference

Adapted for this repository's standards with reference to `openclaw/skills` (`a-stock-analysis`).
