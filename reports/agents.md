# Agent desk (paper trading)

Updated 2026-11-30 11:06 UTC. Runs so far: 150. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4082 | 31 | -100244.35 | -139540.6 |
| control | macro | 83 | 47 | 20.48 | -388.09 |
| control | all | 4165 | 31 | -100223.87 | -139928.69 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: DIGS long at 0.0002887, stop 0.00023096, target 0.00040418, opened 2026-11-30 10:14 UTC
- control: CEO long at 0.0004044, stop 0.00032352, target 0.00056616, opened 2026-11-30 10:26 UTC
- control: ANTS long at 0.0001799, stop 0.00014392, target 0.00025186, opened 2026-11-30 10:51 UTC
- control: GTA 6 Coin long at 0.0001158, stop 9.264e-05, target 0.00016212, opened 2026-11-30 10:54 UTC
- control: RIKU long at 9.82e-05, stop 7.856e-05, target 0.00013748, opened 2026-11-30 10:57 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order ANTS REJECTED by guardrails: desk already has the maximum open positions

