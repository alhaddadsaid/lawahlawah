# Agent desk (paper trading)

Updated 2026-12-20 04:14 UTC. Runs so far: 193. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5111 | 31 | -124193.88 | -173429.87 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5225 | 32 | -125111.33 | -174889.18 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: e/opt long at 0.0001014, stop 8.112e-05, target 0.00014196, opened 2026-12-20 02:27 UTC
- control: Punch long at 0.0009523, stop 0.00076184, target 0.00133322, opened 2026-12-20 02:30 UTC
- control: Santa long at 7.722e-05, stop 6.1776e-05, target 0.000108108, opened 2026-12-20 03:31 UTC
- control: LOLCOIN long at 5.845e-05, stop 4.676e-05, target 8.183e-05, opened 2026-12-20 03:40 UTC
- control: DECLAUDE long at 0.0002049, stop 0.00016392, target 0.00028686, opened 2026-12-20 04:14 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-20 04:14 UTC control: OPENED DECLAUDE long at 0.0002049 (stop 0.00016392, target 0.00028686) - control: frozen v3 rules

