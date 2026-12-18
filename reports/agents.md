# Agent desk (paper trading)

Updated 2026-12-18 12:03 UTC. Runs so far: 186. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4935 | 31 | -119360.0 | -166914.83 |
| control | macro | 112 | 46 | -942.1 | -1475.63 |
| control | all | 5047 | 32 | -120302.1 | -168390.46 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: CATCAB long at 5.102e-05, stop 4.0816e-05, target 7.1428e-05, opened 2026-12-18 11:32 UTC
- control: Achi long at 0.0001226, stop 9.808e-05, target 0.00017164, opened 2026-12-18 11:35 UTC
- control: Punch long at 0.001149, stop 0.0009192, target 0.0016086, opened 2026-12-18 11:47 UTC
- control: GOLD short at 3665.7, stop 3677.86, target 3647.46, opened 2026-12-18 12:00 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order Punch REJECTED by guardrails: Punch already open

