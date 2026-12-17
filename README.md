# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-17T16:52:40+00:00 · 564 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 0 | – | – |
| cn | 均衡多因子 | 26 | 110 | +1.86% | 59% | 35 | -0.84% | 40% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 0 | – | – |
| cn | 蓝筹收益质量 | 26 | 110 | -0.25% | 52% | 35 | -0.00% | 46% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 0 | – | – |
| cn | 资金热度 | 26 | 110 | -0.46% | 48% | 35 | +2.97% | 54% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 0 | – | – |
| cn | 双低选股 | 26 | 110 | +1.54% | 67% | 35 | +0.47% | 60% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 0 | – | – |
| cn | 低波质量 | 26 | 110 | +1.32% | 66% | 35 | -0.78% | 40% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 0 | – | – |
| cn | 趋势质量 | 26 | 110 | +0.80% | 59% | 35 | -0.15% | 46% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 0 | – | – |
| cn | 超跌反转 | 26 | 110 | -0.19% | 50% | 35 | +0.86% | 49% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 0 | – | – |
| cn | 稳健价值 | 26 | 110 | +1.30% | 61% | 35 | +0.20% | 54% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 0 | – | – |
| cn | 缩量回踩 | 26 | 109 | +0.40% | 59% | 34 | +0.35% | 59% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 0 | – | – |
| cn | 放量突破 | 26 | 49 | -0.87% | 51% | 25 | +2.37% | 48% |
| hk | 全球低估值 | 26 | 100 | +0.51% | 54% | 25 | +1.63% | 56% |
| in | 全球低估值 | 25 | 95 | -0.75% | 37% | 20 | -3.46% | 15% |
| jp | 全球低估值 | 25 | 95 | -0.05% | 49% | 20 | -1.13% | 55% |
| kr | 全球低估值 | 26 | 100 | +2.42% | 67% | 25 | +6.75% | 84% |
| tw | 全球低估值 | 26 | 100 | +0.86% | 56% | 25 | +2.37% | 68% |
| us | 全球低估值 | 24 | 100 | +0.13% | 44% | 25 | -0.62% | 48% |
| us | US Momentum Quality | 24 | 100 | -0.00% | 55% | 25 | +0.37% | 48% |

## Latest session

- **asia** finished 2026-12-17T16:51:27+00:00: 15/15 strategies ok
- **us** finished 2026-12-17T02:40:44+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
