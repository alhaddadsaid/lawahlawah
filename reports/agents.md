# Agent desk (paper trading)

Updated 2026-11-29 21:59 UTC. Runs so far: 148. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4044 | 31 | -99952.69 | -138866.69 |
| control | macro | 83 | 47 | 20.48 | -388.09 |
| control | all | 4127 | 31 | -99932.21 | -139254.78 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: PAID long at 0.001057, stop 0.0008456, target 0.0014798, opened 2026-11-29 20:12 UTC
- control: CEO long at 0.0004168, stop 0.00033344, target 0.00058352, opened 2026-11-29 20:31 UTC
- control: depcat long at 6.634e-05, stop 5.3072e-05, target 9.2876e-05, opened 2026-11-29 20:43 UTC
- control: DIGS long at 0.0002633, stop 0.00021064, target 0.00036862, opened 2026-11-29 21:04 UTC
- control: SLOPCORE long at 0.0002584, stop 0.00020672, target 0.00036176, opened 2026-11-29 21:28 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order Artcoin REJECTED by guardrails: desk already has the maximum open positions

