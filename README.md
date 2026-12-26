# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-26T02:32:32+00:00 · 662 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 20 | +5.36% | 95% |
| cn | 均衡多因子 | 32 | 135 | +1.46% | 56% | 65 | +1.55% | 60% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 20 | +0.60% | 60% |
| cn | 蓝筹收益质量 | 32 | 135 | +0.14% | 56% | 65 | -0.12% | 46% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 25 | +0.46% | 52% |
| cn | 资金热度 | 32 | 135 | -0.66% | 49% | 65 | +3.31% | 60% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 20 | +10.95% | 85% |
| cn | 双低选股 | 32 | 135 | +1.61% | 69% | 65 | +4.43% | 72% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 25 | +3.27% | 68% |
| cn | 低波质量 | 32 | 135 | +1.23% | 67% | 65 | +0.19% | 45% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 25 | +2.98% | 52% |
| cn | 趋势质量 | 32 | 135 | +0.54% | 55% | 65 | +1.17% | 46% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 20 | +13.19% | 90% |
| cn | 超跌反转 | 32 | 135 | -0.16% | 49% | 65 | +4.03% | 62% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 25 | +4.95% | 80% |
| cn | 稳健价值 | 32 | 135 | +1.59% | 62% | 65 | +1.52% | 57% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 20 | +2.44% | 70% |
| cn | 缩量回踩 | 32 | 134 | +0.52% | 58% | 64 | +0.18% | 55% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 0 | – | – |
| cn | 放量突破 | 32 | 67 | -0.27% | 48% | 26 | +2.18% | 46% |
| hk | 全球低估值 | 31 | 130 | +0.94% | 62% | 60 | +1.75% | 60% |
| in | 全球低估值 | 30 | 125 | -0.74% | 38% | 55 | -2.84% | 18% |
| jp | 全球低估值 | 31 | 125 | +0.04% | 47% | 55 | -0.93% | 44% |
| kr | 全球低估值 | 31 | 130 | +1.54% | 59% | 60 | +7.01% | 73% |
| tw | 全球低估值 | 31 | 130 | +0.71% | 55% | 60 | +1.82% | 62% |
| us | 全球低估值 | 30 | 125 | +0.23% | 47% | 55 | -0.94% | 47% |
| us | US Momentum Quality | 30 | 125 | -0.26% | 51% | 55 | -0.69% | 40% |

## Latest session

- **asia** finished 2026-12-25T17:21:22+00:00: 11/11 strategies ok (4 skipped)
- **us** finished 2026-12-26T02:32:08+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
