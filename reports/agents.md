# Agent desk (paper trading)

Updated 2026-12-24 12:01 UTC. Runs so far: 209. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5505 | 31 | -134247.79 | -187267.07 |
| control | macro | 128 | 47 | -772.29 | -1391.76 |
| control | all | 5633 | 31 | -135020.08 | -188658.83 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: SPC long at 6.826e-05, stop 5.4608e-05, target 9.5564e-05, opened 2026-12-24 10:54 UTC
- control: GIVEMAS long at 8.455e-05, stop 6.764e-05, target 0.00011837, opened 2026-12-24 11:46 UTC
- control: ZECT long at 0.0001311, stop 0.00010488, target 0.00018354, opened 2026-12-24 11:49 UTC
- control: GOAT long at 0.0001004, stop 8.032e-05, target 0.00014056, opened 2026-12-24 12:01 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-24 12:01 UTC control: OPENED GOAT long at 0.0001004 (stop 8.032e-05, target 0.00014056) - control: frozen v3 rules

