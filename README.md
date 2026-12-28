# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-28T21:03:34+00:00 · 677 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 25 | +6.25% | 92% |
| cn | 均衡多因子 | 33 | 140 | +1.29% | 55% | 70 | +2.09% | 63% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 25 | +2.17% | 68% |
| cn | 蓝筹收益质量 | 33 | 140 | +0.24% | 57% | 70 | +0.49% | 50% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 30 | -1.49% | 43% |
| cn | 资金热度 | 33 | 140 | -0.86% | 48% | 70 | +2.24% | 56% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 25 | +10.29% | 88% |
| cn | 双低选股 | 33 | 140 | +1.70% | 69% | 70 | +4.69% | 74% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 30 | +3.78% | 73% |
| cn | 低波质量 | 33 | 140 | +1.36% | 68% | 70 | +0.63% | 49% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 30 | +2.31% | 50% |
| cn | 趋势质量 | 33 | 140 | +0.39% | 53% | 70 | +1.25% | 47% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 25 | +11.22% | 88% |
| cn | 超跌反转 | 33 | 140 | -0.10% | 50% | 70 | +4.12% | 63% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 30 | +6.00% | 83% |
| cn | 稳健价值 | 33 | 140 | +1.71% | 63% | 70 | +2.18% | 60% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 25 | +2.98% | 72% |
| cn | 缩量回踩 | 33 | 139 | +0.57% | 58% | 69 | +0.67% | 57% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 2 | -14.49% | 50% |
| cn | 放量突破 | 33 | 72 | -0.30% | 47% | 28 | +0.99% | 46% |
| hk | 全球低估值 | 32 | 130 | +0.94% | 62% | 60 | +1.75% | 60% |
| in | 全球低估值 | 31 | 125 | -0.74% | 38% | 55 | -2.84% | 18% |
| jp | 全球低估值 | 32 | 130 | +0.26% | 49% | 60 | -0.60% | 45% |
| kr | 全球低估值 | 32 | 130 | +1.54% | 59% | 60 | +7.01% | 73% |
| tw | 全球低估值 | 32 | 130 | +0.71% | 55% | 60 | +1.82% | 62% |
| us | 全球低估值 | 30 | 125 | +0.23% | 47% | 55 | -0.94% | 47% |
| us | US Momentum Quality | 30 | 125 | -0.26% | 51% | 55 | -0.69% | 40% |

## Latest session

- **asia** finished 2026-12-28T21:01:57+00:00: 15/15 strategies ok
- **us** finished 2026-12-26T02:32:08+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
