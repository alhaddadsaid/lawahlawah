# Agent desk (paper trading)

Updated 2026-12-28 14:09 UTC. Runs so far: 225. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5965 | 31 | -142058.45 | -199595.45 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 6095 | 31 | -142837.66 | -201006.77 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: $1 long at 0.0009547, stop 0.00076376, target 0.00133658, opened 2026-12-28 12:19 UTC
- control: TAPP long at 0.0001161, stop 9.288e-05, target 0.00016254, opened 2026-12-28 13:11 UTC
- control: BUNK long at 1.37e-06, stop 1.096e-06, target 1.918e-06, opened 2026-12-28 13:26 UTC
- control: three long at 0.000711, stop 0.0005688, target 0.0009954, opened 2026-12-28 13:44 UTC
- control: 2027 long at 7.989e-05, stop 6.3912e-05, target 0.000111846, opened 2026-12-28 14:06 UTC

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

