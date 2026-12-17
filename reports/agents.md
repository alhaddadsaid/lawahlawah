# Agent desk (paper trading)

Updated 2026-12-17 14:27 UTC. Runs so far: 182. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4871 | 31 | -118259.85 | -165186.48 |
| control | macro | 110 | 46 | -977.43 | -1503.13 |
| control | all | 4981 | 32 | -119237.28 | -166689.61 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Punch long at 0.001022, stop 0.0008176, target 0.0014308, opened 2026-12-17 12:56 UTC
- control: JIMMY long at 0.0001866, stop 0.00014928, target 0.00026124, opened 2026-12-17 13:21 UTC
- control: ASSTRA long at 0.0002255, stop 0.0001804, target 0.0003157, opened 2026-12-17 14:06 UTC
- control: TETSUO long at 0.0001652, stop 0.00013216, target 0.00023128, opened 2026-12-17 14:27 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-17 14:27 UTC control: OPENED TETSUO long at 0.0001652 (stop 0.00013216, target 0.00023128) - control: frozen v3 rules

