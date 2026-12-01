# Stocks Race 24h Bot (v3 Dip-Accumulation)

[![make.fun · stocks-race-24h-20261201-0400](https://make.fun/badge/stocks-race-24h-20261201-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261201-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261201-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261201-0400/akunpolosan191933-netizen/stocks-race-24h-bot/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261201-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261201-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261201-0400/akunpolosan191933-netizen/stocks-race-24h-bot/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261201-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261201-0400)

A robust tokenized stock trading bot optimized for the make.fun 24-hour race competition (`stocks-race-24h-20261201-0400`).

## Strategy

- **Dip-accumulation**: Buys assets progressively when closes drop $\ge 0.50\%$ below their 60-bar trailing high.
- **Hold-to-flatten**: No early take-profits or technical indicator exits; positions ride until the harness's final flatten.
- **3% slices**: Sizes each buy order at $3\%$ of current portfolio equity.
- **50% cap**: Enforces strict asset weight limits (max $50\%$ per position) and caps price impact at $\le 5$ bps.
- **-5% crash stop only**: Implements a wide stop-loss at $-5.00\%$ loss from cost basis for tail risk protection.

## Local Grading

To grade the bot locally using the kit grader:

```bash
node /home/hatch/workspace/makefun/stocks-race-24h-20261201-kit-fresh/stocks-race-24h-20261201-0400-kit/cli/makefun.mjs grade-local --kit /home/hatch/workspace/makefun/stocks-race-24h-20261201-kit-fresh/stocks-race-24h-20261201-0400-kit --bot . --driver process --worktree
```
