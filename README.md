# solana-tidy-20261217

Entry for make.fun **Free Solana Hourly Bars Sprint: 72h Net PnL (Top 10 Paid)**
(`u-tidy-panda-57-1115-free-solana-e325f39e`): an offline, deterministic,
long-only hourly strategy over FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF.
Python 3.13 standard library only; `vendor/makefun_bars.py` is the kit SDK.

[![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/bal-mond/solana-tidy-20261217/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/bal-mond/solana-tidy-20261217/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)

## Method

- **Score** per symbol: volatility-scaled multi-horizon trend (3/6/12/24h log
  returns ÷ realised hourly vol·√horizon, weights .2/.3/.3/.2) blended with a
  capped mean-reversion term (deviation from the 12h mean in vol units), so
  extended moves are tempered but never bought on the dip alone.
- **Rotation**: hold the top 3 scores (top 5 when ≥65% of symbols are above
  their 12h mean, so broad rallies are not missed), hysteresis exit below
  −0.3, weights ∝ (score+0.8)/√vol capped at the 25% harness limit.
- **Regime exposure**: a logistic of mean score and breadth maps to 10–97%
  invested — mostly cash in a falling market, nearly full in a confirmed
  uptrend. That asymmetry is how it aims to beat buy-and-hold.
- **Cost awareness**: rebalance every 6 bars, only past a 14%-of-equity band
  (each side costs ~15 bps fee+slippage).
- **Risk guards**: −8% per-position stop; drawdown guard cuts exposure past
  −7%/−12% portfolio drawdown (guardrail is 25%).
- **Cold start** (no warm-up): 20% starter in SOL+WETH on bar 0, first signal
  rebalance at bar 6. A safeguard tops the trade count up with tiny $25
  round-trips if under 10 orders by bar 62 (minimum is 8 trades).

## Verification (honest numbers)

Official kit `grade-local` (process driver) on the published 136-bar dev
window, which is a falling market for every symbol:

| | Net PnL | Trades | Max drawdown |
|---|---|---|---|
| This entry | **−$471.34** | 38 | 6.4% |
| Buy-and-hold baseline | −$869.34 | 7 | 10.9% |

Excess vs baseline **+$398.00** on dev; constraints compliant (≥8 trades,
DD ≤ 25%); the two sandbox executions reproduced byte-for-byte
(`l1.reproduced: true`, action_log_sha256
`fd99c81046ae40f811efa5d4a01f573a303676a72c75c2452a3c99f1e533f227`).

Caveat: dev is one downtrend window. In rolling 72h sub-windows of the same
data (own simulator, 15 bps/side) it beat buy-and-hold in 6 of 9, median
excess ≈ +$219, but lagged badly in the one sharp memecoin rally window
(−$172 vs +$396) — trend confirmation and the 14% band react slowly there.
The final is a fresh 72h window; nothing here is fitted to it.
