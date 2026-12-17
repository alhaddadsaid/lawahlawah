# Agent desk (paper trading)

Updated 2026-12-17 05:20 UTC. Runs so far: 181. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4850 | 31 | -118112.92 | -164827.93 |
| control | macro | 109 | 46 | -1124.5 | -1647.28 |
| control | all | 4959 | 32 | -119237.42 | -166475.21 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD long at 3684, stop 3666.91, target 3709.63, opened 2026-12-17 02:01 UTC
- control: BROK long at 0.0001422, stop 0.00011376, target 0.00019908, opened 2026-12-17 04:30 UTC
- control: JIMMY long at 0.0002405, stop 0.0001924, target 0.0003367, opened 2026-12-17 04:45 UTC
- control: POICHONK long at 7.885e-05, stop 6.308e-05, target 0.00011039, opened 2026-12-17 05:19 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: CLOSED BI (stop) P&L $-125.48 normal, $-132.52 pessimistic

