# Agent desk (paper trading)

Updated 2026-12-17 12:26 UTC. Runs so far: 182. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4864 | 31 | -118516.05 | -165364.32 |
| control | macro | 109 | 46 | -1124.5 | -1647.28 |
| control | all | 4973 | 31 | -119640.55 | -167011.6 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD long at 3684, stop 3666.91, target 3709.63, opened 2026-12-17 02:01 UTC
- control: Achi long at 0.0001349, stop 0.00010792, target 0.00018886, opened 2026-12-17 10:43 UTC
- control: BROK long at 0.0001158, stop 9.264e-05, target 0.00016212, opened 2026-12-17 10:52 UTC
- control: TETSUO long at 0.0001895, stop 0.0001516, target 0.0002653, opened 2026-12-17 11:10 UTC
- control: ASSTRA long at 0.0001795, stop 0.0001436, target 0.0002513, opened 2026-12-17 12:26 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-17 12:26 UTC control: OPENED ASSTRA long at 0.0001795 (stop 0.0001436, target 0.0002513) - control: frozen v3 rules

