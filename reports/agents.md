# Agent desk (paper trading)

Updated 2026-12-29 04:09 UTC. Runs so far: 227. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6007 | 31 | -142505.19 | -200461.49 |
| control | macro | 131 | 47 | -900.56 | -1536.74 |
| control | all | 6138 | 31 | -143405.75 | -201998.23 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD short at 1.06769, stop 1.0684, target 1.06663, opened 2026-12-29 00:57 UTC
- control: e/acc long at 0.0002297, stop 0.00018376, target 0.00032158, opened 2026-12-29 03:01 UTC
- control: Punch long at 0.0008639, stop 0.00069112, target 0.00120946, opened 2026-12-29 03:05 UTC
- control: AGI long at 8.338e-05, stop 6.6704e-05, target 0.000116732, opened 2026-12-29 04:03 UTC
- control: NUKE long at 6.336e-05, stop 5.0688e-05, target 8.8704e-05, opened 2026-12-29 04:06 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order CLANK REJECTED by guardrails: desk already has the maximum open positions

