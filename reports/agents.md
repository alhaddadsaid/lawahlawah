# Agent desk (paper trading)

Updated 2026-12-17 03:51 UTC. Runs so far: 181. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4838 | 31 | -117761.14 | -164362.09 |
| control | macro | 109 | 46 | -1124.5 | -1647.28 |
| control | all | 4947 | 32 | -118885.64 | -166009.37 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: BI long at 0.0001587, stop 0.00012696, target 0.00022218, opened 2026-12-17 01:54 UTC
- control: Punch long at 0.001024, stop 0.0008192, target 0.0014336, opened 2026-12-17 01:58 UTC
- control: GOLD long at 3684, stop 3666.91, target 3709.63, opened 2026-12-17 02:01 UTC
- control: DOOMSDAY long at 0.0003286, stop 0.00026288, target 0.00046004, opened 2026-12-17 03:14 UTC
- control: POICHONK long at 0.0001981, stop 0.00015848, target 0.00027734, opened 2026-12-17 03:51 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-17 03:51 UTC control: OPENED POICHONK long at 0.0001981 (stop 0.00015848, target 0.00027734) - control: frozen v3 rules

