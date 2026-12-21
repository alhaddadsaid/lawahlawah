# Agent desk (paper trading)

Updated 2026-12-21 19:32 UTC. Runs so far: 199. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5248 | 31 | -127913.19 | -178458.96 |
| control | macro | 119 | 47 | -736.41 | -1304.59 |
| control | all | 5367 | 31 | -128649.6 | -179763.55 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GBPUSD short at 1.27729, stop 1.27864, target 1.27526, opened 2026-12-21 17:02 UTC
- control: FROGBOY long at 7.088e-05, stop 5.6704e-05, target 9.9232e-05, opened 2026-12-21 17:54 UTC
- control: にくまる long at 5.367e-05, stop 4.2936e-05, target 7.5138e-05, opened 2026-12-21 18:06 UTC
- control: SLOP long at 5.401e-05, stop 4.3208e-05, target 7.5614e-05, opened 2026-12-21 18:52 UTC
- control: MIRIN long at 5.844e-05, stop 4.6752e-05, target 8.1816e-05, opened 2026-12-21 19:17 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order MISANTHROPIC REJECTED by guardrails: desk already has the maximum open positions

