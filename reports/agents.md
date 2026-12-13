# Agent desk (paper trading)

Updated 2026-12-13 05:54 UTC. Runs so far: 174. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4691 | 31 | -113755.33 | -158951.33 |
| control | macro | 100 | 47 | -201.86 | -676.37 |
| control | all | 4791 | 32 | -113957.19 | -159627.7 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: FAUCAT long at 0.0001133, stop 9.064e-05, target 0.00015862, opened 2026-12-13 04:20 UTC
- control: BEAT long at 5.941e-05, stop 4.7528e-05, target 8.3174e-05, opened 2026-12-13 04:44 UTC
- control: CONCENTRIC long at 0.0001284, stop 0.00010272, target 0.00017976, opened 2026-12-13 05:15 UTC
- control: BITPENGU long at 5.228e-05, stop 4.1824e-05, target 7.3192e-05, opened 2026-12-13 05:45 UTC
- control: ZK256 long at 0.0001208, stop 9.664e-05, target 0.00016912, opened 2026-12-13 05:48 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order HeavyPulp REJECTED by guardrails: desk already has the maximum open positions

