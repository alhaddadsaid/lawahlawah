# Agent desk (paper trading)

Updated 2026-12-04 08:00 UTC. Runs so far: 155. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4208 | 31 | -103712.46 | -144212.13 |
| control | macro | 87 | 46 | -439.16 | -866.73 |
| control | all | 4295 | 31 | -104151.62 | -145078.86 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: q/acc long at 5.4e-05, stop 4.32e-05, target 7.56e-05, opened 2026-12-04 07:51 UTC
- control: KROOBERT long at 7.751e-05, stop 6.2008e-05, target 0.000108514, opened 2026-12-04 07:54 UTC
- control: OPCAT long at 0.0001111, stop 8.888e-05, target 0.00015554, opened 2026-12-04 07:57 UTC
- control: Jordglob long at 7.256e-05, stop 5.8048e-05, target 0.000101584, opened 2026-12-04 08:00 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-04 08:00 UTC control: OPENED Jordglob long at 7.256e-05 (stop 5.8048e-05, target 0.000101584) - control: frozen v3 rules

