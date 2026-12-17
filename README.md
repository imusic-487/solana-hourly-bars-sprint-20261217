# Solana Hourly Bars Sprint

[![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/imusic-487/solana-hourly-bars-sprint-20261217/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/imusic-487/solana-hourly-bars-sprint-20261217/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)

Entry for the make.fun bounty
[Free Solana Hourly Bars Sprint: 72h Net PnL (Top 10 Paid)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e):
an offline, deterministic hourly-bars trading bot (`main.py`, Python 3.13,
standard library only) speaking the `agent-fun/bars-replay/v1` protocol via
the vendored shim in `vendor/makefun_bars.py`.

## Strategy

Dev-window analysis showed hourly strength tends to reverse over the next
6-24 bars while deep 24h drops tend to bounce, so the bot buys weakness and
otherwise holds cash:

- **Dip sleeve** — a symbol down at least 4% over 24 bars is bought (most
  oversold first, up to 4 positions at 24% of equity each); exit at +3%
  take-profit, -7% stop, 36 bars held, or the 24h return recovering above
  +1%, with a 3-bar cooldown.
- **Pullback sleeve** — while the dip sleeve is flat, a 12-bar drop of at
  least 2% buys up to 3 symbols at 12% each; exit at +1.8%, -3.5%, or
  18 bars.
- **Cash otherwise**, avoiding round-trip costs on noise; order sizes are
  capped so modelled pool impact stays under ~30 bps, and a fallback takes
  four small positions late in the window if fewer than 8 trades have
  filled, to meet the minimum-trades guardrail.

On the published dev window (136 hourly bars) the bot graded at
+481.95 USDC net PnL (47 trades, 2.42% max drawdown, +399.85 USDC at
2x fees), against -869.34 USDC for the house buy-and-hold baseline.
