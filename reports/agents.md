# Agent desk (paper trading)

Updated 2026-12-08 03:02 UTC. Runs so far: 165. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4470 | 31 | -109649.93 | -152684.5 |
| control | macro | 89 | 45 | -643.89 | -1075.68 |
| control | all | 4559 | 31 | -110293.82 | -153760.18 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD short at 1.08707, stop 1.08803, target 1.08564, opened 2026-12-07 11:00 UTC
- control: Pistacio long at 0.0001631, stop 0.00013048, target 0.00022834, opened 2026-12-08 01:36 UTC
- control: MEMESTONK long at 6.89e-05, stop 5.512e-05, target 9.646e-05, opened 2026-12-08 01:58 UTC
- control: SANTAHAT long at 0.0001356, stop 0.00010848, target 0.00018984, opened 2026-12-08 02:56 UTC
- control: Jerkbot long at 5.773e-05, stop 4.6184e-05, target 8.0822e-05, opened 2026-12-08 03:02 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-08 03:02 UTC control: OPENED Jerkbot long at 5.773e-05 (stop 4.6184e-05, target 8.0822e-05) - control: frozen v3 rules

