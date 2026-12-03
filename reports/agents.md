# Agent desk (paper trading)

Updated 2026-12-03 13:28 UTC. Runs so far: 154. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4187 | 31 | -103176.26 | -143474.27 |
| control | macro | 87 | 46 | -439.16 | -866.73 |
| control | all | 4274 | 31 | -103615.42 | -144341.0 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: JIMMY long at 0.0001183, stop 9.464e-05, target 0.00016562, opened 2026-12-03 11:38 UTC
- control: TERMINUS long at 0.0001285, stop 0.0001028, target 0.0001799, opened 2026-12-03 12:52 UTC
- control: Warren long at 0.01177, stop 0.009416, target 0.016478, opened 2026-12-03 13:13 UTC
- control: PQC long at 0.00032, stop 0.000256, target 0.000448, opened 2026-12-03 13:16 UTC
- control: Jellykit long at 0.0001544, stop 0.00012352, target 0.00021616, opened 2026-12-03 13:28 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-03 13:28 UTC control: OPENED Jellykit long at 0.0001544 (stop 0.00012352, target 0.00021616) - control: frozen v3 rules

