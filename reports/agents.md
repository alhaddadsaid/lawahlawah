# Agent desk (paper trading)

Updated 2026-12-18 17:08 UTC. Runs so far: 187. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4954 | 31 | -119630.01 | -167372.77 |
| control | macro | 113 | 47 | -796.21 | -1333.86 |
| control | all | 5067 | 32 | -120426.22 | -168706.63 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: SHIBU long at 6.688e-05, stop 5.3504e-05, target 9.3632e-05, opened 2026-12-18 16:01 UTC
- control: Punch long at 0.001069, stop 0.0008552, target 0.0014966, opened 2026-12-18 16:04 UTC
- control: e/opt long at 0.000208, stop 0.0001664, target 0.0002912, opened 2026-12-18 16:29 UTC
- control: CatFi long at 0.0001448, stop 0.00011584, target 0.00020272, opened 2026-12-18 16:41 UTC
- control: BITCAT long at 5.131e-05, stop 4.1048e-05, target 7.1834e-05, opened 2026-12-18 17:08 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-18 17:08 UTC control: OPENED BITCAT long at 5.131e-05 (stop 4.1048e-05, target 7.1834e-05) - control: frozen v3 rules

