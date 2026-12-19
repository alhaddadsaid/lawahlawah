# Agent desk (paper trading)

Updated 2026-12-19 19:42 UTC. Runs so far: 191. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5073 | 31 | -123275.6 | -172145.39 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5187 | 32 | -124193.05 | -173604.7 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Achi long at 0.0001373, stop 0.00010984, target 0.00019222, opened 2026-12-19 17:59 UTC
- control: Punch long at 0.001136, stop 0.0009088, target 0.0015904, opened 2026-12-19 18:32 UTC
- control: 4 long at 0.0001004, stop 8.032e-05, target 0.00014056, opened 2026-12-19 19:27 UTC
- control: SixM long at 9.996e-05, stop 7.9968e-05, target 0.000139944, opened 2026-12-19 19:33 UTC
- control: Santa long at 0.0001279, stop 0.00010232, target 0.00017906, opened 2026-12-19 19:39 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key

