# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-31T02:56:39+00:00 · 713 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 35 | +4.52% | 80% |
| cn | 均衡多因子 | 35 | 150 | +1.61% | 56% | 80 | +1.83% | 61% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 35 | +3.25% | 77% |
| cn | 蓝筹收益质量 | 35 | 150 | +0.38% | 59% | 80 | +1.17% | 56% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 40 | -1.92% | 38% |
| cn | 资金热度 | 35 | 150 | -0.97% | 47% | 80 | +1.51% | 52% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 35 | +9.37% | 86% |
| cn | 双低选股 | 35 | 150 | +1.65% | 69% | 80 | +5.57% | 78% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 40 | +5.17% | 78% |
| cn | 低波质量 | 35 | 150 | +1.33% | 67% | 80 | +1.40% | 54% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 40 | +0.88% | 48% |
| cn | 趋势质量 | 35 | 150 | +0.46% | 53% | 80 | +1.28% | 49% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 35 | +9.63% | 80% |
| cn | 超跌反转 | 35 | 150 | -0.17% | 49% | 80 | +4.10% | 64% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 40 | +7.67% | 88% |
| cn | 稳健价值 | 35 | 150 | +1.65% | 63% | 80 | +3.33% | 65% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 35 | +2.24% | 66% |
| cn | 缩量回踩 | 35 | 149 | +0.61% | 58% | 79 | +0.58% | 56% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 6 | -3.80% | 67% |
| cn | 放量突破 | 35 | 80 | +0.25% | 50% | 32 | +1.06% | 50% |
| hk | 全球低估值 | 34 | 140 | +1.05% | 64% | 70 | +2.45% | 64% |
| in | 全球低估值 | 33 | 140 | -0.56% | 40% | 70 | -2.34% | 24% |
| jp | 全球低估值 | 34 | 140 | +0.50% | 53% | 70 | -0.02% | 47% |
| kr | 全球低估值 | 34 | 140 | +1.80% | 62% | 70 | +6.42% | 71% |
| tw | 全球低估值 | 34 | 140 | +0.98% | 58% | 70 | +2.19% | 64% |
| us | 全球低估值 | 33 | 140 | +0.15% | 46% | 70 | -0.44% | 50% |
| us | US Momentum Quality | 33 | 140 | -0.30% | 51% | 70 | +0.04% | 47% |

## Latest session

- **asia** finished 2026-12-30T17:56:36+00:00: 15/15 strategies ok
- **us** finished 2026-12-31T02:56:14+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
