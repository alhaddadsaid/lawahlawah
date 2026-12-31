# Agent desk (paper trading)

Updated 2026-12-31 13:30 UTC. Runs so far: 235. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6223 | 31 | -147415.46 | -207461.25 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6361 | 31 | -148879.8 | -209603.98 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: PLUTO long at 6.213e-05, stop 4.9704e-05, target 8.6982e-05, opened 2026-12-31 12:59 UTC
- control: RAT long at 0.0001164, stop 9.312e-05, target 0.00016296, opened 2026-12-31 13:02 UTC
- control: Punch long at 0.001027, stop 0.0008216, target 0.0014378, opened 2026-12-31 13:11 UTC
- control: VIRUS long at 6.478e-05, stop 5.1824e-05, target 9.0692e-05, opened 2026-12-31 13:24 UTC
- control: LUL long at 8.411e-05, stop 6.7288e-05, target 0.000117754, opened 2026-12-31 13:30 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-31 13:30 UTC control: OPENED LUL long at 8.411e-05 (stop 6.7288e-05, target 0.000117754) - control: frozen v3 rules

