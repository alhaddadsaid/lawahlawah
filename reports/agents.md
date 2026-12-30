# Agent desk (paper trading)

Updated 2026-12-30 18:14 UTC. Runs so far: 232. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6149 | 31 | -145450.44 | -204787.64 |
| control | macro | 135 | 46 | -1115.18 | -1778.59 |
| control | all | 6284 | 31 | -146565.62 | -206566.23 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Punch long at 0.0009457, stop 0.00075656, target 0.00132398, opened 2026-12-30 16:57 UTC
- control: 2028 long at 0.000163, stop 0.0001304, target 0.0002282, opened 2026-12-30 17:49 UTC
- control: GBPUSD long at 1.27108, stop 1.2698, target 1.27301, opened 2026-12-30 18:01 UTC
- control: Neinhorn long at 5.054e-05, stop 4.0432e-05, target 7.0756e-05, opened 2026-12-30 18:10 UTC
- control: mimbo long at 0.0001318, stop 0.00010544, target 0.00018452, opened 2026-12-30 18:14 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-30 18:14 UTC control: OPENED mimbo long at 0.0001318 (stop 0.00010544, target 0.00018452) - control: frozen v3 rules

