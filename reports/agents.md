# Agent desk (paper trading)

Updated 2026-12-21 04:11 UTC. Runs so far: 197. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5201 | 31 | -126561.9 | -176660.26 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5315 | 31 | -127479.35 | -178119.57 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GBPUSD short at 1.27818, stop 1.27944, target 1.2763, opened 2026-12-21 00:02 UTC
- control: EURUSD long at 1.06918, stop 1.06801, target 1.07093, opened 2026-12-21 01:00 UTC
- control: FROGBOY long at 0.0001135, stop 9.08e-05, target 0.0001589, opened 2026-12-21 03:01 UTC
- control: KIN3TIQ long at 8.938e-05, stop 7.1504e-05, target 0.000125132, opened 2026-12-21 03:28 UTC
- control: SLOP long at 6.301e-05, stop 5.0408e-05, target 8.8214e-05, opened 2026-12-21 03:56 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order KIN3TIQ REJECTED by guardrails: desk already has the maximum open positions

