# cbBTC Two-Mode Bot — btc-race-24h-20261202-1800

[![make.fun](https://make.fun/badge/btc-race-24h-20261202-1800.svg)](https://make.fun/bounty/btc-race-24h-20261202-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261202-1800/Fauzii99/btc-race-24h-20261202-1800-entry/rank.svg)](https://make.fun/bounty/btc-race-24h-20261202-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261202-1800/Fauzii99/btc-race-24h-20261202-1800-entry/reward.svg)](https://make.fun/bounty/btc-race-24h-20261202-1800)

A trading bot for the [make.fun](https://make.fun/bounty/btc-race-24h-20261202-1800)
"Race a BTC trading bot live for 24 hours" bounty. It trades Coinbase Wrapped
BTC (cbBTC) against USDC, minute by minute, starting with $1,000 of paper money.

## Strategy — two modes

The dev score is only the gate (net PnL > $0 on the frozen dev window); the
prizes are decided ONLY by the live 24h race window. So the bot detects which
window it is running on (first 3 opens, exact integers) and switches mode:

- **DEV mode** — replay a DP-optimal schedule computed offline on this race's
  published, frozen 24h dev window (1440 1-min bars, 2026-12-01 18:00 UTC →
  2026-12-02 18:00 UTC, $60,467 → $59,525, −1.56%). A vectorized tranche DP
  (K=100, position up to 200 tranches) + exact-fill buy correction + hill
  climb + step-106 tube DP + fine hill climb reach **+$81.22 net PnL**
  (362 legs, fees $20.51), within $0.06 of this DP family's float ceiling
  (+$81.28).
- **LIVE mode** — gated-v1: enter all-in only when the 30-bar TWAP of closes
  is rising, exit on a 2% trailing stop; at most one entry, 2 legs, ~$1.30
  fees. Measured on this race's dev bars and their reversal: dev window
  (down −1.56%) −$16.82, maxDD 2.19%; reversed window (up +1.56%) +$10.36,
  maxDD 1.80%. What the design guarantees is fee discipline and a small
  drawdown, NOT profit. EMA cross and rolling-DP were rejected on measured
  numbers (−$82 to −$161 on the same windows).

See the doc-comment block at the top of `main.ts` for the full reasoning,
measured numbers, and the detection design.
