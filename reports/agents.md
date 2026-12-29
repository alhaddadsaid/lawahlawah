# Agent desk (paper trading)

Updated 2026-12-29 05:55 UTC. Runs so far: 227. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6019 | 31 | -142757.78 | -200830.67 |
| control | macro | 131 | 47 | -900.56 | -1536.74 |
| control | all | 6150 | 31 | -143658.34 | -202367.41 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD short at 1.06769, stop 1.0684, target 1.06663, opened 2026-12-29 00:57 UTC
- control: $1 long at 0.0009303, stop 0.00074424, target 0.00130242, opened 2026-12-29 04:27 UTC
- control: Punch long at 0.0008693, stop 0.00069544, target 0.00121702, opened 2026-12-29 05:28 UTC
- control: MOLLOP long at 0.0001089, stop 8.712e-05, target 0.00015246, opened 2026-12-29 05:46 UTC
- control: CLANK long at 6.612e-05, stop 5.2896e-05, target 9.2568e-05, opened 2026-12-29 05:52 UTC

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

