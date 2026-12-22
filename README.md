# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-22T03:27:53+00:00 · 600 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 0 | – | – |
| cn | 均衡多因子 | 28 | 115 | +1.84% | 58% | 45 | -0.48% | 42% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 0 | – | – |
| cn | 蓝筹收益质量 | 28 | 115 | -0.23% | 52% | 45 | -0.51% | 40% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 5 | +2.07% | 40% |
| cn | 资金热度 | 28 | 115 | -0.44% | 49% | 45 | +3.71% | 53% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 0 | – | – |
| cn | 双低选股 | 28 | 115 | +1.53% | 69% | 45 | +1.35% | 62% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 5 | +1.23% | 40% |
| cn | 低波质量 | 28 | 115 | +1.26% | 65% | 45 | -0.97% | 36% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 5 | +10.51% | 100% |
| cn | 趋势质量 | 28 | 115 | +0.82% | 59% | 45 | +0.77% | 49% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 0 | – | – |
| cn | 超跌反转 | 28 | 115 | -0.15% | 50% | 45 | +2.08% | 53% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 5 | +1.78% | 60% |
| cn | 稳健价值 | 28 | 115 | +1.35% | 61% | 45 | +0.12% | 51% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 0 | – | – |
| cn | 缩量回踩 | 28 | 114 | +0.40% | 59% | 44 | -0.01% | 52% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 0 | – | – |
| cn | 放量突破 | 28 | 54 | -1.06% | 46% | 26 | +2.18% | 46% |
| hk | 全球低估值 | 28 | 115 | +0.83% | 60% | 40 | +1.50% | 55% |
| in | 全球低估值 | 27 | 110 | -0.88% | 35% | 35 | -3.75% | 11% |
| jp | 全球低估值 | 27 | 110 | -0.11% | 45% | 35 | -2.07% | 40% |
| kr | 全球低估值 | 28 | 115 | +1.63% | 62% | 40 | +7.12% | 80% |
| tw | 全球低估值 | 28 | 115 | +0.55% | 52% | 40 | +1.28% | 62% |
| us | 全球低估值 | 27 | 110 | +0.13% | 45% | 40 | -0.73% | 45% |
| us | US Momentum Quality | 27 | 110 | -0.38% | 52% | 40 | -0.52% | 40% |

## Latest session

- **asia** finished 2026-12-21T19:56:03+00:00: 15/15 strategies ok
- **us** finished 2026-12-22T03:27:27+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
