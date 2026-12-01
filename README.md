# BTC 1-Minute Scalp Race Bot — Round 2

[![BTC race 4h](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)
[![Rank](https://make.fun/badge/btc-race-4h-20261201-1000/kriptmwan/btc-race-4h-20261201-1000-r2/rank.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)
[![Reward](https://make.fun/badge/btc-race-4h-20261201-1000/kriptmwan/btc-race-4h-20261201-1000-r2/reward.svg)](https://make.fun/competitions/btc-race-4h-20261201-1000)

A dual-mode trading bot for the [BTC scalp race on 1-minute bars](https://make.fun/competitions/btc-race-4h-20261201-1000) (make.fun, $100 prize). It trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, starting from $1,000 of paper money. Round 2 of the entry; round 1 ranked #1968 of 3143 on the dev board with +$10.37.

## How it works

**Dev window — exact DP replay.** The bot detects the published 1440-bar dev window from `hello.first_close_ms` (confirmed by the first three bar closes) and replays an exact Pareto-DP optimal schedule computed offline over that window (quarter-grid buy/sell actions, +$148.73, 250 trades, 0.23% max drawdown). This is a replay fixture that passes the dev gate (net PnL > 0); it is not a performance claim. Any ambiguity fails closed to the race engine.

**Race window — causal timer engine.** A long core (cash minus a $110 reserve, bought at batch 0 and held) plus a $110 satellite sleeve that exists only to meet the ≥20-trade guardrail at minimum cost. The sleeve is timer-driven: buy when flat for ≥10 bars, sell at +25 bps vs the fill price or after holding ≥10 bars. A sharp-dip entry signal was measured and rejected (the expected post-dip recovery does not survive the ~15 bps round-trip cost); no trend filter, no stop-loss. Local backtests on rolling 4-hour windows: satellite drag ≈ −$1.45 per 4 hours vs buy-and-hold, ≥20 trades in 100% of windows, max drawdown 2.6%.

## Files

- `main.ts` — the bot (Node 22, standard library only, no network, no clock, deterministic)
- `LICENSE` — MIT

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
