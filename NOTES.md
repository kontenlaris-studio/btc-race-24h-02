# BTC Race 24h-02 — notes

## Contract
- Slug `btc-race-24h-20261130-0200`, $100 / 50 places, OBJECTIVE live race.
- Capital $1,000 USDC, long only, max 1 position, up to 100% equity.
- Costs: 4 bps fee + 2 bps slippage per leg + constant-product impact vs the
  bar's open depth (~15 bps per leg at full size on this tape's ~$650k depth;
  full round trip ~39 bps).
- Dev gate: net PnL > $0 on the 1,440-bar dev tape. Race bar: >= 1 trade and
  max drawdown <= 25% on the fresh 24h window starting Tue 1 Dec 05:03 WIB.
- Entries close Tue 1 Dec 04:48 WIB; result due 23 Dec. Fee null.

## Strategy: dip-buy-and-hold (fresh, NOT the 4h dip-core from yesterday)
Buy the first close >= 0.5% below the window's first open, full size. Exit on
take-profit (+2% of cost), trailing stop (-1.5% from peak value), or hard stop
(-2% of cost). Re-arm after an exit. Fallback market buy at tradable bar 1200
if no trade has happened yet (never triggers on the dev tape; it exists so a
dip-less final window still trades).

## Why not trend-following
Tested first, on the dev tape with the exact fill model (next-open fills, fee +
slippage + depth impact): Donchian(60/90/120) + EMA(60/240) breakouts all lost
(-$0.80 to -$25.25, 6-12 trades); longer Donchian(180/240/360) breakouts lost
(-$3.45 to -$29.18); z-score mean reversion vs the 240-bar mean lost
(-$7.14 to -$44.09). The tape is range-bound (+0.15% B&H) with ~1% hourly
swings and no hourly momentum (lag-1 autocorr 0.06); breakouts fire at local
tops and mean reversion buys into falling knives. Every house baseline loses
on this tape too (see below), so the bar for passing the gate is beating
buy-and-hold by $2.77, not beating a strong trend.

## Validation
Kit `grade-local --driver process` (exact harness, two runs, deterministic):
- Dev tape: **net PnL +$20.21**, 1 round trip (2 fills), win rate 1.0, max
  drawdown 1.00%, fees $0.81, guardrails met. (My Python prototype of the same
  rules estimated +$17.93; the harness's exact fill model gives +$20.21.)
- Same config, out-of-sample on two other independent 24h cbBTC windows
  (Nov 23 and Nov 17 kits, Python prototype with the same fill model):
  +$21.44 (DD 0.34%) and +$17.07. TP 2% was chosen for the best worst-case
  across the three windows (TP 2.5%/3%/3.5% scored higher on the dev tape but
  as low as +$2.65 on the Nov 17 window).
- House baselines, dev tape (grade-local): buy-and-hold -$2.77, momentum
  -$3.26, ADX-momentum -$22.29, RSI-Bollinger -$48.08, EMA-cross -$86.30.
- Oracle best single round trip on the dev tape: +$39.93 (buy bar 752, sell
  bar 1241) — the strategy captures about half of the best achievable trade.

## Bug found during grading
First grade-local run failed at batch 635: `TypeError: Cannot mix BigInt and
other types` — the state's position record stores cost as `cost` (bigint),
not `cost_quote_units` (the wire type's string field). Fixed in main.ts; the
re-run passed cleanly with 0 rejected orders.

## Files
- `main.ts` — bot (bars-replay/v1, Node 22). One real revision edit after the
  first draft: the `held.cost` fix above.
- `vendor/makefun-bars.ts` — byte-identical to the kit's `sdk/makefun-bars.ts`
  (sha256 9677370b...).
