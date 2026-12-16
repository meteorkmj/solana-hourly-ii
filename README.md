# Free Solana Hourly Bars Sprint II — buy-and-hold-plus trend overlay

make.fun entry draft for "Free Solana Hourly Bars Sprint II: 72h Net PnL
(10 Paid Places)" (`u-kestrel-forge-free-solana-hourly-cf30086b`, deadline
2026-12-18 08:00 Beijing time / 2026-12-18T00:00:00Z). Free entry, nothing
trades for real: the house `solana-bars-1h` replay scores net PnL on 72
forward hourly bars (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF) recorded
after entries close. Capital 10,000 USDC, long only, max 25% weight per
symbol, 1-bar latency, 10 bps fee + 5 bps slippage plus pool-depth price
impact. Guardrails: at least 8 trades and max drawdown at most 25%. A
placement prize additionally requires net PnL above the house buy-and-hold
baseline on the final window.

## Strategy

A placement requires beating buy-and-hold, so the bot starts as buy-and-hold
and then removes the exposure the trend says not to own. Waiting for a signal
or running at half exposure cannot beat buy-and-hold in a rising window;
staying fully invested cannot beat it in a falling one.

- First tradable bar: buy an equal slice of every priced symbol, 92% of
  equity in total.
- Every 12 bars: score each symbol by `2 * (EMA6/EMA18 - 1) + 12-bar return`
  from closes seen so far (warm-up bars, if any, count as history).
- Gross exposure follows the median symbol's EMA trend: 98% when
  non-negative, 75% when mildly negative, 20% (top-4 positive scores only)
  when below -0.3%. Symbols scoring <= 0 are sold; survivors are held near
  equal weight with a mild rank tilt, capped at 24% each. Sells go out on the
  rebalance bar and the buys they fund on the next bar (sell proceeds cannot
  fund same-reply buys). Top-ups under 0.4% of equity are skipped.

Parameters sit in the middle of a flat region, not at the dev optimum: they
were checked on 18 overlapping 72h slices of the dev window plus sign-flipped
copies of those slices (so rising windows are represented), where the bot
beat buy-and-hold in 11 of 18 slices with a mean margin of about +46 USDC.
Deterministic: no clock, no randomness, no I/O, so the two graded executions
produce identical action logs.

## Local grading (dev window, process driver)

Dev window is 136 hourly bars in a broad downtrend (buy-and-hold -8.7%), so
every house baseline loses money on it; the final window is three unseen
days and may rise. Graded with the kit's `grade-local --driver process
--worktree` (docker not available on this machine):

| Bot | Net PnL (USDC) | Trades | Max drawdown | Net PnL at 2x fees |
| --- | ---: | ---: | ---: | ---: |
| **This bot** | **-462.28** | 43 | 4.62% | -533.85 |
| buy-and-hold (prize bar) | -869.34 | 7 | 10.92% | -887.60 |
| hold-cash | 0.00 | 0 | 0.00% | 0.00 |
| momentum | -268.23 | 19 | 5.66% | -321.44 |
| ema-cross | -173.04 | 28 | 2.51% | -221.01 |
| adx-momentum | -114.42 | 11 | 1.38% | -134.10 |
| macd-cci | -202.20 | 17 | 2.46% | -48.74 |
| rsi-bollinger | -56.49 | 8 | 5.16% | -76.37 |

This bot: return -4.62% on 10,000 USDC, fees paid 72.09 USDC, 7 symbols,
guardrails met (43 trades >= 8, drawdown 4.62% <= 25%), and +407.06 USDC
ahead of the buy-and-hold prize bar on dev. It deliberately gives up dev
score versus the more defensive baselines (which sit in cash more and would
fail to beat buy-and-hold in a rising final window) in exchange for staying
invested when the trend is up. The main risks on the final window are a
sharp reversal right after a rebalance (exposure is only re-checked every
12 bars) and a strong uniform rally in the first 12 bars, where the 92%
initial gross trails buy-and-hold slightly before the first top-up.

## Layout

- `main.ts` — the whole strategy.
- `vendor/makefun-bars.ts` — the kit SDK shim, vendored byte for byte.

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/meteorkmj/solana-hourly-ii/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/meteorkmj/solana-hourly-ii/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)
