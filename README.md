# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-30T02:55:00+00:00 · 696 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 30 | +5.17% | 87% |
| cn | 均衡多因子 | 34 | 145 | +1.42% | 55% | 75 | +2.04% | 63% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 30 | +3.10% | 73% |
| cn | 蓝筹收益质量 | 34 | 145 | +0.32% | 59% | 75 | +0.97% | 53% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 35 | -1.20% | 40% |
| cn | 资金热度 | 34 | 145 | -0.85% | 48% | 75 | +1.71% | 53% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 30 | +9.37% | 87% |
| cn | 双低选股 | 34 | 145 | +1.66% | 69% | 75 | +5.13% | 76% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 35 | +4.75% | 77% |
| cn | 低波质量 | 34 | 145 | +1.31% | 66% | 75 | +1.14% | 52% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 35 | +1.25% | 49% |
| cn | 趋势质量 | 34 | 145 | +0.31% | 52% | 75 | +1.25% | 48% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 30 | +10.30% | 83% |
| cn | 超跌反转 | 34 | 145 | -0.16% | 49% | 75 | +3.72% | 61% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 35 | +7.22% | 86% |
| cn | 稳健价值 | 34 | 145 | +1.70% | 63% | 75 | +2.88% | 63% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 30 | +2.52% | 67% |
| cn | 缩量回踩 | 34 | 144 | +0.60% | 58% | 74 | +0.63% | 55% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 6 | -3.80% | 67% |
| cn | 放量突破 | 34 | 77 | -0.01% | 49% | 32 | +1.06% | 50% |
| hk | 全球低估值 | 33 | 130 | +0.94% | 62% | 60 | +1.75% | 60% |
| in | 全球低估值 | 32 | 125 | -0.74% | 38% | 55 | -2.84% | 18% |
| jp | 全球低估值 | 33 | 130 | +0.26% | 49% | 60 | -0.60% | 45% |
| kr | 全球低估值 | 33 | 130 | +1.54% | 59% | 60 | +7.01% | 73% |
| tw | 全球低估值 | 33 | 130 | +0.71% | 55% | 60 | +1.82% | 62% |
| us | 全球低估值 | 32 | 130 | +0.25% | 48% | 60 | -0.36% | 48% |
| us | US Momentum Quality | 32 | 130 | -0.25% | 52% | 60 | -0.75% | 42% |

## Latest session

- **asia** finished 2026-12-29T18:16:25+00:00: 15/15 strategies ok
- **us** finished 2026-12-30T02:54:54+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
