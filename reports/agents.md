# Agent desk (paper trading)

Updated 2026-12-22 00:59 UTC. Runs so far: 200. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5270 | 31 | -128604.73 | -179358.43 |
| control | macro | 120 | 47 | -848.65 | -1421.93 |
| control | all | 5390 | 31 | -129453.38 | -180780.36 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GBPUSD short at 1.27729, stop 1.27864, target 1.27526, opened 2026-12-21 17:02 UTC
- control: PsyopAnime long at 0.0005115, stop 0.0004092, target 0.0007161, opened 2026-12-21 23:03 UTC
- control: SLOP long at 7.471e-05, stop 5.9768e-05, target 0.000104594, opened 2026-12-21 23:39 UTC
- control: OBLIT long at 0.0001077, stop 8.616e-05, target 0.00015078, opened 2026-12-22 00:44 UTC
- control: testicle long at 0.0004887, stop 0.00039096, target 0.00068418, opened 2026-12-22 00:53 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order OBLIT REJECTED by guardrails: desk already has the maximum open positions

