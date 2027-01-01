# Agent desk (paper trading)

Updated 2027-01-01 04:07 UTC. Runs so far: 237. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6286 | 31 | -148975.21 | -209627.15 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6424 | 31 | -150439.55 | -211769.88 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: 20267 long at 8.167e-05, stop 6.5336e-05, target 0.000114338, opened 2027-01-01 03:19 UTC
- control: Punch long at 0.00094, stop 0.000752, target 0.001316, opened 2027-01-01 03:25 UTC
- control: GABL long at 6.458e-05, stop 5.1664e-05, target 9.0412e-05, opened 2027-01-01 03:58 UTC
- control: SF long at 0.0001801, stop 0.00014408, target 0.00025214, opened 2027-01-01 04:07 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2027-01-01 04:07 UTC control: OPENED SF long at 0.0001801 (stop 0.00014408, target 0.00025214) - control: frozen v3 rules

