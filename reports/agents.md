# Agent desk (paper trading)

Updated 2026-12-28 12:01 UTC. Runs so far: 225. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5960 | 31 | -142143.79 | -199627.32 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 6090 | 31 | -142923.0 | -201038.64 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: LOOKSMAX long at 0.0002677, stop 0.00021416, target 0.00037478, opened 2026-12-28 10:15 UTC
- control: Hedwig long at 0.0001068, stop 8.544e-05, target 0.00014952, opened 2026-12-28 11:00 UTC
- control: CTO long at 0.0001226, stop 9.808e-05, target 0.00017164, opened 2026-12-28 11:15 UTC
- control: 2027 long at 0.000111, stop 8.88e-05, target 0.0001554, opened 2026-12-28 11:37 UTC
- control: Punch long at 0.0006937, stop 0.00055496, target 0.00097118, opened 2026-12-28 12:01 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-28 12:01 UTC control: OPENED Punch long at 0.0006937 (stop 0.00055496, target 0.00097118) - control: frozen v3 rules

