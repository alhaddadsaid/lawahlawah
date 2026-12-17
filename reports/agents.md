# Agent desk (paper trading)

Updated 2026-12-17 22:07 UTC. Runs so far: 183. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4891 | 31 | -118932.12 | -166046.63 |
| control | macro | 112 | 46 | -942.1 | -1475.63 |
| control | all | 5003 | 31 | -119874.22 | -167522.26 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: JIMMY long at 0.000163, stop 0.0001304, target 0.0002282, opened 2026-12-17 21:03 UTC
- control: ASSTRA long at 9.023e-05, stop 7.2184e-05, target 0.000126322, opened 2026-12-17 21:12 UTC
- control: Punch long at 0.0007928, stop 0.00063424, target 0.00110992, opened 2026-12-17 21:18 UTC
- control: Achi long at 0.0001294, stop 0.00010352, target 0.00018116, opened 2026-12-17 21:21 UTC
- control: Jesus long at 0.0001871, stop 0.00014968, target 0.00026194, opened 2026-12-17 21:27 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order Punch REJECTED by guardrails: desk already has the maximum open positions

