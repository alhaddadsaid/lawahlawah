# Agent desk (paper trading)

Updated 2026-12-30 22:11 UTC. Runs so far: 233. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6163 | 31 | -145971.36 | -205438.79 |
| control | macro | 136 | 46 | -1224.65 | -1892.72 |
| control | all | 6299 | 31 | -147196.01 | -207331.51 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: 2028 long at 0.0001306, stop 0.00010448, target 0.00018284, opened 2026-12-30 20:52 UTC
- control: GBPUSD long at 1.26995, stop 1.26861, target 1.27197, opened 2026-12-30 21:01 UTC
- control: SAPLING long at 0.001294, stop 0.0010352, target 0.0018116, opened 2026-12-30 21:10 UTC
- control: WHOSRIGHT long at 9.832e-05, stop 7.8656e-05, target 0.000137648, opened 2026-12-30 21:16 UTC
- control: PNN long at 8.254e-05, stop 6.6032e-05, target 0.000115556, opened 2026-12-30 22:11 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-30 22:11 UTC control: OPENED PNN long at 8.254e-05 (stop 6.6032e-05, target 0.000115556) - control: frozen v3 rules

