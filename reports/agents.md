# Agent desk (paper trading)

Updated 2026-12-29 20:18 UTC. Runs so far: 229. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6067 | 31 | -143299.35 | -201850.68 |
| control | macro | 133 | 47 | -887.14 | -1540.3 |
| control | all | 6200 | 31 | -144186.49 | -203390.98 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: MOLLOP long at 0.0001383, stop 0.00011064, target 0.00019362, opened 2026-12-29 19:05 UTC
- control: three long at 0.0007084, stop 0.00056672, target 0.00099176, opened 2026-12-29 19:17 UTC
- control: Punch long at 0.0007368, stop 0.00058944, target 0.00103152, opened 2026-12-29 19:23 UTC
- control: EURUSD long at 1.0627, stop 1.0614, target 1.06465, opened 2026-12-29 20:00 UTC
- control: Qavvi long at 0.000123, stop 9.84e-05, target 0.0001722, opened 2026-12-29 20:15 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order $1 REJECTED by guardrails: desk already has the maximum open positions

