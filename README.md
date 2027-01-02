# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2027-01-02T02:50:17+00:00 · 729 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 [AI] | 13 | 65 | +2.75% | 65% | 40 | +3.26% | 70% |
| cn | 均衡多因子 | 36 | 155 | +1.47% | 54% | 85 | +1.24% | 58% |
| cn | 蓝筹收益质量 [AI] | 13 | 65 | -1.01% | 42% | 40 | +3.18% | 78% |
| cn | 蓝筹收益质量 | 36 | 155 | +0.37% | 59% | 85 | +1.32% | 59% |
| cn | 资金热度 [AI] | 14 | 70 | +1.48% | 54% | 45 | -2.04% | 40% |
| cn | 资金热度 | 36 | 155 | -1.05% | 45% | 85 | +1.68% | 54% |
| cn | 双低选股 [AI] | 13 | 65 | +2.27% | 75% | 40 | +9.81% | 88% |
| cn | 双低选股 | 36 | 155 | +1.63% | 69% | 85 | +5.99% | 79% |
| cn | 低波质量 [AI] | 14 | 70 | +0.87% | 66% | 45 | +4.94% | 78% |
| cn | 低波质量 | 36 | 155 | +1.25% | 66% | 85 | +1.56% | 55% |
| cn | 趋势质量 [AI] | 14 | 70 | +0.58% | 50% | 45 | +1.34% | 51% |
| cn | 趋势质量 | 36 | 155 | +0.44% | 52% | 85 | +1.62% | 51% |
| cn | 超跌反转 [AI] | 13 | 65 | +2.35% | 69% | 40 | +10.06% | 82% |
| cn | 超跌反转 | 36 | 155 | -0.37% | 48% | 85 | +4.22% | 66% |
| cn | 稳健价值 [AI] | 14 | 70 | +1.11% | 57% | 45 | +7.33% | 89% |
| cn | 稳健价值 | 36 | 155 | +1.56% | 61% | 85 | +3.54% | 67% |
| cn | 缩量回踩 [AI] | 13 | 65 | +0.73% | 66% | 40 | +2.66% | 68% |
| cn | 缩量回踩 | 36 | 154 | +0.58% | 57% | 84 | +0.53% | 56% |
| cn | 放量突破 [AI] | 7 | 23 | +3.32% | 78% | 6 | -3.80% | 67% |
| cn | 放量突破 | 36 | 85 | +0.05% | 49% | 32 | +1.06% | 50% |
| hk | 全球低估值 | 35 | 150 | +1.16% | 65% | 80 | +2.75% | 68% |
| in | 全球低估值 | 35 | 150 | -0.50% | 41% | 80 | -2.15% | 26% |
| jp | 全球低估值 | 34 | 145 | +0.51% | 53% | 75 | +0.17% | 49% |
| kr | 全球低估值 | 34 | 145 | +1.82% | 63% | 75 | +6.61% | 72% |
| tw | 全球低估值 | 35 | 150 | +1.02% | 59% | 80 | +2.99% | 69% |
| us | 全球低估值 | 34 | 145 | +0.21% | 47% | 75 | -0.28% | 51% |
| us | US Momentum Quality | 34 | 145 | -0.30% | 51% | 75 | +0.15% | 49% |

## Latest session

- **asia** finished 2027-01-01T18:28:55+00:00: 1/1 strategies ok (14 skipped)
- **us** finished 2027-01-02T02:50:08+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
