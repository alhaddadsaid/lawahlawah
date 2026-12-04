# Agent desk (paper trading)

Updated 2026-12-04 13:17 UTC. Runs so far: 155. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4224 | 31 | -103780.14 | -144442.16 |
| control | macro | 87 | 46 | -439.16 | -866.73 |
| control | all | 4311 | 31 | -104219.3 | -145308.89 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: TSOTCHKE long at 0.0001647, stop 0.00013176, target 0.00023058, opened 2026-12-04 12:19 UTC
- control: OPCAT long at 0.0001742, stop 0.00013936, target 0.00024388, opened 2026-12-04 12:22 UTC
- control: Warren long at 0.01787, stop 0.014296, target 0.025018, opened 2026-12-04 12:31 UTC
- control: PQC long at 0.0002964, stop 0.00023712, target 0.00041496, opened 2026-12-04 12:59 UTC
- control: Jordglob long at 8.064e-05, stop 6.4512e-05, target 0.000112896, opened 2026-12-04 13:17 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-04 13:17 UTC control: OPENED Jordglob long at 8.064e-05 (stop 6.4512e-05, target 0.000112896) - control: frozen v3 rules

