# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-23T17:33:23+00:00 · 632 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 10 | +4.72% | 90% |
| cn | 均衡多因子 | 30 | 125 | +1.59% | 56% | 55 | +0.79% | 53% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 10 | -1.53% | 40% |
| cn | 蓝筹收益质量 | 30 | 125 | -0.03% | 54% | 55 | -0.50% | 42% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 15 | +1.44% | 53% |
| cn | 资金热度 | 30 | 125 | -0.41% | 50% | 55 | +3.44% | 58% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 10 | +12.15% | 90% |
| cn | 双低选股 | 30 | 125 | +1.50% | 67% | 55 | +3.36% | 67% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 15 | +2.03% | 60% |
| cn | 低波质量 | 30 | 125 | +1.16% | 65% | 55 | -0.52% | 40% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 15 | +3.31% | 60% |
| cn | 趋势质量 | 30 | 125 | +0.64% | 57% | 55 | +0.93% | 47% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 10 | +15.40% | 90% |
| cn | 超跌反转 | 30 | 125 | -0.17% | 49% | 55 | +3.12% | 56% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 15 | +3.53% | 73% |
| cn | 稳健价值 | 30 | 125 | +1.30% | 61% | 55 | +0.82% | 55% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 10 | +1.94% | 60% |
| cn | 缩量回踩 | 30 | 124 | +0.23% | 56% | 54 | +0.04% | 52% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 0 | – | – |
| cn | 放量突破 | 30 | 57 | -1.10% | 46% | 26 | +2.18% | 46% |
| hk | 全球低估值 | 30 | 115 | +0.83% | 60% | 45 | +1.40% | 56% |
| in | 全球低估值 | 29 | 115 | -0.83% | 36% | 45 | -2.94% | 18% |
| jp | 全球低估值 | 29 | 110 | -0.11% | 45% | 40 | -2.33% | 38% |
| kr | 全球低估值 | 30 | 115 | +1.63% | 62% | 45 | +7.87% | 82% |
| tw | 全球低估值 | 30 | 115 | +0.55% | 52% | 45 | +1.14% | 62% |
| us | 全球低估值 | 28 | 110 | +0.13% | 45% | 40 | -0.73% | 45% |
| us | US Momentum Quality | 28 | 110 | -0.38% | 52% | 40 | -0.52% | 40% |

## Latest session

- **asia** finished 2026-12-23T17:32:07+00:00: 15/15 strategies ok
- **us** finished 2026-12-23T02:45:02+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
