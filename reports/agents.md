# Agent desk (paper trading)

Updated 2026-12-19 01:35 UTC. Runs so far: 188. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4997 | 31 | -121508.24 | -169643.85 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5111 | 31 | -122425.69 | -171103.16 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: ATTENTION long at 6.975e-05, stop 5.58e-05, target 9.765e-05, opened 2026-12-18 23:54 UTC
- control: CatFi long at 7.769e-05, stop 6.2152e-05, target 0.000108766, opened 2026-12-19 00:37 UTC
- control: Claude long at 0.0002575, stop 0.000206, target 0.0003605, opened 2026-12-19 01:13 UTC
- control: Punch long at 0.001229, stop 0.0009832, target 0.0017206, opened 2026-12-19 01:19 UTC
- control: TENEO long at 7.884e-05, stop 6.3072e-05, target 0.000110376, opened 2026-12-19 01:25 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order Claude REJECTED by guardrails: desk already has the maximum open positions

