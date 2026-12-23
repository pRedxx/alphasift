# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-23T02:45:08+00:00 · 617 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 5 | +4.68% | 100% |
| cn | 均衡多因子 | 29 | 120 | +1.65% | 57% | 50 | +0.05% | 48% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 5 | -1.46% | 40% |
| cn | 蓝筹收益质量 | 29 | 120 | -0.19% | 52% | 50 | -0.60% | 40% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 10 | +1.85% | 50% |
| cn | 资金热度 | 29 | 120 | -0.49% | 48% | 50 | +3.65% | 56% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 5 | +10.63% | 80% |
| cn | 双低选股 | 29 | 120 | +1.46% | 67% | 50 | +2.26% | 64% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 10 | +2.39% | 60% |
| cn | 低波质量 | 29 | 120 | +1.09% | 63% | 50 | -0.79% | 38% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 10 | +5.60% | 70% |
| cn | 趋势质量 | 29 | 120 | +0.74% | 57% | 50 | +1.13% | 48% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 5 | +11.88% | 80% |
| cn | 超跌反转 | 29 | 120 | -0.16% | 49% | 50 | +2.09% | 52% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 10 | +4.40% | 70% |
| cn | 稳健价值 | 29 | 120 | +1.26% | 59% | 50 | +0.76% | 54% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 5 | +1.19% | 60% |
| cn | 缩量回踩 | 29 | 119 | +0.24% | 56% | 49 | +0.02% | 53% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 0 | – | – |
| cn | 放量突破 | 29 | 56 | -0.96% | 46% | 26 | +2.18% | 46% |
| hk | 全球低估值 | 29 | 115 | +0.83% | 60% | 40 | +1.50% | 55% |
| in | 全球低估值 | 28 | 110 | -0.88% | 35% | 35 | -3.75% | 11% |
| jp | 全球低估值 | 28 | 110 | -0.11% | 45% | 35 | -2.07% | 40% |
| kr | 全球低估值 | 29 | 115 | +1.63% | 62% | 40 | +7.12% | 80% |
| tw | 全球低估值 | 29 | 115 | +0.55% | 52% | 40 | +1.28% | 62% |
| us | 全球低估值 | 28 | 110 | +0.13% | 45% | 40 | -0.73% | 45% |
| us | US Momentum Quality | 28 | 110 | -0.38% | 52% | 40 | -0.52% | 40% |

## Latest session

- **asia** finished 2026-12-22T17:41:12+00:00: 15/15 strategies ok
- **us** finished 2026-12-23T02:45:02+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
