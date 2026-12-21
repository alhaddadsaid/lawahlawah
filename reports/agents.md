# Agent desk (paper trading)

Updated 2026-12-21 09:14 UTC. Runs so far: 198. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5216 | 31 | -127187.32 | -177423.51 |
| control | macro | 117 | 46 | -1020.71 | -1577.67 |
| control | all | 5333 | 31 | -128208.03 | -179001.18 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: SLOP long at 8.12e-05, stop 6.496e-05, target 0.00011368, opened 2026-12-21 07:35 UTC
- control: BUTTHOLE long at 0.0004527, stop 0.00036216, target 0.00063378, opened 2026-12-21 08:22 UTC
- control: MIRIN long at 9.166e-05, stop 7.3328e-05, target 0.000128324, opened 2026-12-21 09:13 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: CLOSED GBPUSD (stop) P&L $-131.68 normal, $-137.73 pessimistic

