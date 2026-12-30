# Agent desk (paper trading)

Updated 2026-12-30 08:28 UTC. Runs so far: 231. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6113 | 31 | -144918.48 | -203900.1 |
| control | macro | 134 | 46 | -1005.3 | -1662.31 |
| control | all | 6247 | 31 | -145923.78 | -205562.41 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: PCT long at 0.0001291, stop 0.00010328, target 0.00018074, opened 2026-12-30 06:50 UTC
- control: $1 long at 0.0008204, stop 0.00065632, target 0.00114856, opened 2026-12-30 07:06 UTC
- control: 2028 long at 6.812e-05, stop 5.4496e-05, target 9.5368e-05, opened 2026-12-30 07:30 UTC
- control: MEME2027 long at 8.9e-05, stop 7.12e-05, target 0.0001246, opened 2026-12-30 07:48 UTC
- control: USEDGTR long at 8.104e-05, stop 6.4832e-05, target 0.000113456, opened 2026-12-30 08:28 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-30 08:28 UTC control: OPENED USEDGTR long at 8.104e-05 (stop 6.4832e-05, target 0.000113456) - control: frozen v3 rules

