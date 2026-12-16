# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-16T09:56:49+00:00 · 537 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 55 | +2.56% | 64% | 0 | – | – |
| cn | 均衡多因子 | 24 | 100 | +1.81% | 58% | 25 | -0.51% | 44% |
| cn | 蓝筹收益质量 [AI] | 13 | 55 | -0.96% | 45% | 0 | – | – |
| cn | 蓝筹收益质量 | 24 | 100 | -0.15% | 55% | 25 | +0.79% | 56% |
| cn | 资金热度 [AI] | 14 | 60 | +0.92% | 53% | 0 | – | – |
| cn | 资金热度 | 24 | 100 | -0.57% | 50% | 25 | +3.64% | 56% |
| cn | 双低选股 [AI] | 13 | 55 | +1.79% | 73% | 0 | – | – |
| cn | 双低选股 | 24 | 100 | +1.21% | 66% | 25 | +0.90% | 68% |
| cn | 低波质量 [AI] | 14 | 60 | +0.80% | 62% | 0 | – | – |
| cn | 低波质量 | 24 | 100 | +1.31% | 65% | 25 | -0.16% | 48% |
| cn | 趋势质量 [AI] | 14 | 60 | +0.28% | 47% | 0 | – | – |
| cn | 趋势质量 | 24 | 100 | +0.45% | 57% | 25 | +0.27% | 52% |
| cn | 超跌反转 [AI] | 13 | 55 | +2.62% | 73% | 0 | – | – |
| cn | 超跌反转 | 24 | 100 | -0.21% | 49% | 25 | +0.16% | 44% |
| cn | 稳健价值 [AI] | 14 | 60 | +1.17% | 55% | 0 | – | – |
| cn | 稳健价值 | 24 | 100 | +1.45% | 62% | 25 | +0.77% | 60% |
| cn | 缩量回踩 [AI] | 13 | 55 | +0.61% | 64% | 0 | – | – |
| cn | 缩量回踩 | 24 | 99 | +0.48% | 60% | 24 | +0.26% | 62% |
| cn | 放量突破 [AI] | 7 | 16 | +3.15% | 81% | 0 | – | – |
| cn | 放量突破 | 24 | 42 | -1.64% | 48% | 18 | +4.13% | 56% |
| hk | 全球低估值 | 25 | 95 | +0.45% | 54% | 25 | +1.63% | 56% |
| in | 全球低估值 | 24 | 90 | -0.67% | 38% | 14 | -3.96% | 14% |
| jp | 全球低估值 | 24 | 90 | -0.29% | 48% | 20 | -1.13% | 55% |
| kr | 全球低估值 | 25 | 95 | +2.60% | 68% | 25 | +6.75% | 84% |
| tw | 全球低估值 | 25 | 95 | +0.65% | 54% | 25 | +2.37% | 68% |
| us | 全球低估值 | 23 | 90 | +0.33% | 48% | 15 | +1.90% | 60% |
| us | US Momentum Quality | 23 | 90 | +0.04% | 57% | 15 | -0.20% | 47% |

## Latest session

- **asia** finished 2026-12-16T04:52:28+00:00: 5/15 strategies ok
  - cn balanced_alpha: failed stale CN snapshot quote_date 2026-12-15 < 2026-12-16
  - cn blue_chip_income: failed stale CN snapshot quote_date 2026-12-15 < 2026-12-16
  - cn capital_heat: failed stale CN snapshot quote_date 2026-12-15 < 2026-12-16
  - cn dual_low: failed stale CN snapshot quote_date 2026-12-15 < 2026-12-16
  - cn low_volatility_quality: failed stale CN snapshot quote_date 2026-12-15 < 2026-12-16
  - cn momentum_quality: failed stale CN snapshot quote_date 2026-12-15 < 2026-12-16
  - cn oversold_reversal: failed stale CN snapshot quote_date 2026-12-15 < 2026-12-16
  - cn quality_value: failed stale CN snapshot quote_date 2026-12-15 < 2026-12-16
  - cn shrink_pullback: failed stale CN snapshot quote_date 2026-12-15 < 2026-12-16
  - cn volume_breakout: failed stale CN snapshot quote_date 2026-12-15 < 2026-12-16
- **us** finished 2026-12-16T09:56:43+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
