# Agent desk (paper trading)

Updated 2026-12-20 17:20 UTC. Runs so far: 195. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5150 | 31 | -125831.34 | -175425.34 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5264 | 31 | -126748.79 | -176884.65 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: OTC long at 0.001494, stop 0.0011952, target 0.0020916, opened 2026-12-20 15:33 UTC
- control: PAID long at 0.0009757, stop 0.00078056, target 0.00136598, opened 2026-12-20 15:39 UTC
- control: slopcannon long at 0.0001026, stop 8.208e-05, target 0.00014364, opened 2026-12-20 16:52 UTC
- control: three long at 0.000681, stop 0.0005448, target 0.0009534, opened 2026-12-20 17:17 UTC
- control: SI long at 6.002e-05, stop 4.8016e-05, target 8.4028e-05, opened 2026-12-20 17:20 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-20 17:20 UTC control: OPENED SI long at 6.002e-05 (stop 4.8016e-05, target 8.4028e-05) - control: frozen v3 rules

