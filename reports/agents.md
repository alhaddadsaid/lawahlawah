# Agent desk (paper trading)

Updated 2026-12-23 08:41 UTC. Runs so far: 205. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5385 | 31 | -131515.26 | -183373.85 |
| control | macro | 127 | 46 | -913.53 | -1527.74 |
| control | all | 5512 | 31 | -132428.79 | -184901.59 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: three long at 0.0006324, stop 0.00050592, target 0.00088536, opened 2026-12-23 07:13 UTC
- control: Punch long at 0.0007051, stop 0.00056408, target 0.00098714, opened 2026-12-23 08:10 UTC
- control: ROBO long at 0.0002644, stop 0.00021152, target 0.00037016, opened 2026-12-23 08:32 UTC
- control: RYOSHI  long at 0.0001159, stop 9.272e-05, target 0.00016226, opened 2026-12-23 08:35 UTC
- control: DOUGH long at 8.113e-05, stop 6.4904e-05, target 0.000113582, opened 2026-12-23 08:41 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-23 08:41 UTC control: OPENED DOUGH long at 8.113e-05 (stop 6.4904e-05, target 0.000113582) - control: frozen v3 rules

