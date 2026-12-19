# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-19T01:31:18+00:00 · 583 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 0 | – | – |
| cn | 均衡多因子 | 27 | 115 | +1.84% | 58% | 40 | -1.04% | 38% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 0 | – | – |
| cn | 蓝筹收益质量 | 27 | 115 | -0.23% | 52% | 40 | -0.41% | 40% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 0 | – | – |
| cn | 资金热度 | 27 | 115 | -0.44% | 49% | 40 | +3.32% | 52% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 0 | – | – |
| cn | 双低选股 | 27 | 115 | +1.53% | 69% | 40 | +0.33% | 57% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 0 | – | – |
| cn | 低波质量 | 27 | 115 | +1.26% | 65% | 40 | -1.24% | 35% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 0 | – | – |
| cn | 趋势质量 | 27 | 115 | +0.82% | 59% | 40 | -0.31% | 42% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 0 | – | – |
| cn | 超跌反转 | 27 | 115 | -0.15% | 50% | 40 | +1.43% | 52% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 0 | – | – |
| cn | 稳健价值 | 27 | 115 | +1.35% | 61% | 40 | -0.13% | 50% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 0 | – | – |
| cn | 缩量回踩 | 27 | 114 | +0.40% | 59% | 39 | -0.22% | 54% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 0 | – | – |
| cn | 放量突破 | 27 | 54 | -1.06% | 46% | 26 | +2.18% | 46% |
| hk | 全球低估值 | 27 | 110 | +0.72% | 58% | 35 | +1.52% | 54% |
| in | 全球低估值 | 26 | 110 | -0.88% | 35% | 35 | -3.75% | 11% |
| jp | 全球低估值 | 26 | 105 | -0.00% | 47% | 30 | -2.19% | 40% |
| kr | 全球低估值 | 27 | 110 | +1.90% | 65% | 35 | +6.48% | 80% |
| tw | 全球低估值 | 27 | 110 | +0.72% | 55% | 35 | +1.61% | 66% |
| us | 全球低估值 | 26 | 105 | +0.06% | 43% | 30 | -0.46% | 50% |
| us | US Momentum Quality | 26 | 105 | -0.26% | 52% | 30 | +0.77% | 50% |

## Latest session

- **asia** finished 2026-12-18T16:29:01+00:00: 15/15 strategies ok
- **us** finished 2026-12-19T01:30:42+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
