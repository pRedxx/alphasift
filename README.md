# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-24T17:28:04+00:00 · 649 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 15 | +6.10% | 93% |
| cn | 均衡多因子 | 31 | 130 | +1.39% | 55% | 60 | +1.36% | 57% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 15 | -1.18% | 47% |
| cn | 蓝筹收益质量 | 31 | 130 | +0.05% | 55% | 60 | -0.63% | 42% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 20 | +0.81% | 55% |
| cn | 资金热度 | 31 | 130 | -0.76% | 48% | 59 | +3.76% | 61% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 15 | +12.33% | 80% |
| cn | 双低选股 | 31 | 130 | +1.58% | 68% | 60 | +4.21% | 70% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 20 | +2.14% | 65% |
| cn | 低波质量 | 31 | 130 | +1.17% | 65% | 60 | -0.53% | 42% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 20 | +3.08% | 55% |
| cn | 趋势质量 | 31 | 130 | +0.68% | 56% | 60 | +1.05% | 47% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 15 | +14.94% | 87% |
| cn | 超跌反转 | 31 | 130 | -0.11% | 49% | 60 | +3.60% | 58% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 20 | +3.41% | 75% |
| cn | 稳健价值 | 31 | 130 | +1.39% | 61% | 60 | +0.87% | 55% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 15 | +1.35% | 60% |
| cn | 缩量回踩 | 31 | 129 | +0.40% | 57% | 59 | -0.06% | 53% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 0 | – | – |
| cn | 放量突破 | 31 | 62 | -0.91% | 45% | 26 | +2.18% | 46% |
| hk | 全球低估值 | 31 | 120 | +0.92% | 61% | 50 | +1.47% | 56% |
| in | 全球低估值 | 30 | 120 | -0.83% | 37% | 50 | -2.89% | 18% |
| jp | 全球低估值 | 30 | 115 | -0.22% | 44% | 45 | -1.73% | 40% |
| kr | 全球低估值 | 31 | 120 | +1.46% | 60% | 50 | +6.49% | 74% |
| tw | 全球低估值 | 31 | 120 | +0.43% | 52% | 50 | +1.96% | 64% |
| us | 全球低估值 | 29 | 119 | +0.25% | 47% | 49 | -0.36% | 51% |
| us | US Momentum Quality | 29 | 120 | -0.20% | 52% | 50 | -0.31% | 42% |

## Latest session

- **asia** finished 2026-12-24T17:27:00+00:00: 15/15 strategies ok
- **us** finished 2026-12-24T02:52:36+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
