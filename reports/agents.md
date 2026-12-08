# Agent desk (paper trading)

Updated 2026-12-08 09:22 UTC. Runs so far: 166. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4480 | 31 | -109993.1 | -153121.43 |
| control | macro | 90 | 46 | -501.21 | -938.22 |
| control | all | 4570 | 31 | -110494.31 | -154059.65 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD short at 3812.2, stop 3827.44, target 3789.35, opened 2026-12-08 07:33 UTC
- control: PsyopAnime long at 0.0006611, stop 0.00052888, target 0.00092554, opened 2026-12-08 07:36 UTC
- control: BITCOINER long at 0.000129, stop 0.0001032, target 0.0001806, opened 2026-12-08 08:00 UTC
- control: WAJ long at 9.632e-05, stop 7.7056e-05, target 0.000134848, opened 2026-12-08 09:19 UTC
- control: Pikku long at 7.299e-05, stop 5.8392e-05, target 0.000102186, opened 2026-12-08 09:22 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-08 09:22 UTC control: OPENED Pikku long at 7.299e-05 (stop 5.8392e-05, target 0.000102186) - control: frozen v3 rules

