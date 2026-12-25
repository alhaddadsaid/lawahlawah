# Agent desk (paper trading)

Updated 2026-12-25 07:12 UTC. Runs so far: 212. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5586 | 31 | -135939.76 | -189746.39 |
| control | macro | 129 | 47 | -919.03 | -1543.87 |
| control | all | 5715 | 31 | -136858.79 | -191290.26 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD long at 1.07043, stop 1.06975, target 1.07147, opened 2026-12-25 02:00 UTC
- control: GOAT long at 6.038e-05, stop 4.8304e-05, target 8.4532e-05, opened 2026-12-25 05:16 UTC
- control: KM long at 0.0004648, stop 0.00037184, target 0.00065072, opened 2026-12-25 05:19 UTC
- control: Jesus long at 0.0001876, stop 0.00015008, target 0.00026264, opened 2026-12-25 05:35 UTC
- control: JESUS long at 9.622e-05, stop 7.6976e-05, target 0.000134708, opened 2026-12-25 06:32 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order ULTRON REJECTED by guardrails: desk already has the maximum open positions

