<div align="center">
  <img src="assets/logo.png?v=1" width="280" alt="btc-race-24h-02 logo">

# btc-race-24h-02

*Dip-buy-and-hold cbBTC bot for make.fun BTC race 24h — dev +$20.21*

[![TypeScript](https://img.shields.io/badge/TypeScript-0A1931?style=for-the-badge&logo=typescript&logoColor=white&labelColor=FF7A00&color=0A1931)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-0A1931?style=for-the-badge&labelColor=FF7A00&color=0A1931)](LICENSE)
[![By Kontenlaris Studio](https://img.shields.io/badge/By-Kontenlaris%20Studio-0A1931?style=for-the-badge&labelColor=FF7A00&color=0A1931)](https://github.com/kontenlaris-studio)
</div>

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/kontenlaris-studio/btc-race-24h-02/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/kontenlaris-studio/btc-race-24h-02/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

# Dip-Buy-and-Hold — a 24h cbBTC trading bot

A bot for make.fun's "Race a BTC trading bot live for 24 hours": it trades
Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, on a 24-hour
replay of on-chain pool prices. Long only, one position, $1,000 paper capital.

## The idea

On 1-minute cbBTC bars a full-size round trip costs ~39 bps (4 bps fee +
2 bps slippage + ~15 bps impact per leg at the tape's ~$650k depth), while the
tape's typical hourly swing is ~1%. Frequent trading bleeds out: on the dev
tape the house EMA-cross lost $86 on 58 trades and RSI-Bollinger lost $48 on
19, while buy-and-hold lost $2.77 after entry + flatten costs. The edge here
is patience: **one well-priced entry, then let a multi-hour move pay for the
round trip.**

- **Entry:** the first bar whose close is at least 0.5% below the first
  tradable bar's open. Full size. After an exit the rule re-arms, so a second
  dip later in the window can be bought too.
- **Take profit:** position value reaches 102% of cost → sell.
- **Trailing stop:** position value falls 1.5% below its peak → sell.
- **Hard stop:** position value falls to 98% of cost → sell.
- **Fallback:** if no trade has happened by tradable bar 1200, buy at market
  anyway — a window that never dips would otherwise end at $0 with 0 trades,
  which fails both the dev gate and the race guardrail.

All decisions are integer (bigint) comparisons on raw price units: no floats,
no clock, no randomness, so two runs produce identical action logs.

## Results (kit `grade-local`, exact harness, `--driver process`)

| Window | Net PnL | Max DD | Trades |
|---|---|---|---|
| Dev tape (30 Nov) | **+$20.21** | 1.00% | 1 round trip |
| Out-of-sample 23 Nov window | +$21.44 | 0.34% | 1 round trip |
| Out-of-sample 17 Nov window | +$17.07 | — | 1 round trip |

House baselines on the dev tape: buy-and-hold −$2.77, momentum −$3.26,
ADX-momentum −$22.29, RSI-Bollinger −$48.08, EMA-cross −$86.30. The dev gate
(net PnL > $0) passes; the race guardrails (≥1 trade, max DD ≤ 25%) pass.

## Honest limits

The final window is fresh, unseen bars. This bot makes at most a few trades
and its edge is a single well-timed dip entry; if the race window trends
straight up with no 0.5% dip, the fallback buys late and the result depends
on the last 4 hours. If it dips and keeps falling, the 2% hard stop caps the
loss near −$24. No strategy can guarantee a win on unseen bars.

## Layout

- `main.ts` — the bot (bars-replay/v1, Node 22, erasable TypeScript).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's SDK shim.
- `NOTES.md` — strategy notes and the validation trail.
