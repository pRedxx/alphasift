# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-16T20:03:27+00:00 · 547 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 60 | +2.88% | 65% | 0 | – | – |
| cn | 均衡多因子 | 25 | 105 | +1.95% | 59% | 30 | -0.70% | 40% |
| cn | 蓝筹收益质量 [AI] | 13 | 60 | -0.93% | 45% | 0 | – | – |
| cn | 蓝筹收益质量 | 25 | 105 | -0.17% | 54% | 30 | +0.33% | 50% |
| cn | 资金热度 [AI] | 14 | 65 | +1.18% | 54% | 0 | – | – |
| cn | 资金热度 | 25 | 105 | -0.60% | 49% | 30 | +3.17% | 57% |
| cn | 双低选股 [AI] | 13 | 60 | +2.09% | 75% | 0 | – | – |
| cn | 双低选股 | 25 | 105 | +1.40% | 67% | 30 | +0.61% | 63% |
| cn | 低波质量 [AI] | 14 | 65 | +0.86% | 65% | 0 | – | – |
| cn | 低波质量 | 25 | 105 | +1.35% | 67% | 30 | -0.46% | 43% |
| cn | 趋势质量 [AI] | 14 | 65 | +0.62% | 51% | 0 | – | – |
| cn | 趋势质量 | 25 | 105 | +0.66% | 59% | 30 | -0.03% | 47% |
| cn | 超跌反转 [AI] | 13 | 60 | +2.64% | 72% | 0 | – | – |
| cn | 超跌反转 | 25 | 105 | -0.15% | 50% | 30 | +0.47% | 47% |
| cn | 稳健价值 [AI] | 14 | 65 | +1.15% | 57% | 0 | – | – |
| cn | 稳健价值 | 25 | 105 | +1.41% | 62% | 30 | +0.42% | 57% |
| cn | 缩量回踩 [AI] | 13 | 60 | +0.77% | 67% | 0 | – | – |
| cn | 缩量回踩 | 25 | 104 | +0.50% | 61% | 29 | +0.36% | 62% |
| cn | 放量突破 [AI] | 7 | 18 | +2.73% | 72% | 0 | – | – |
| cn | 放量突破 | 25 | 44 | -1.59% | 45% | 21 | +3.65% | 57% |
| hk | 全球低估值 | 25 | 100 | +0.51% | 54% | 25 | +1.63% | 56% |
| in | 全球低估值 | 24 | 95 | -0.75% | 37% | 20 | -3.46% | 15% |
| jp | 全球低估值 | 24 | 95 | -0.05% | 49% | 20 | -1.13% | 55% |
| kr | 全球低估值 | 25 | 100 | +2.42% | 67% | 25 | +6.75% | 84% |
| tw | 全球低估值 | 25 | 100 | +0.86% | 56% | 25 | +2.37% | 68% |
| us | 全球低估值 | 23 | 90 | +0.33% | 48% | 15 | +1.90% | 60% |
| us | US Momentum Quality | 23 | 90 | +0.04% | 57% | 15 | -0.20% | 47% |

## Latest session

- **asia** finished 2026-12-16T20:02:18+00:00: 10/10 strategies ok (5 skipped)
- **us** finished 2026-12-16T09:56:43+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
