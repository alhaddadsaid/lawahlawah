# Agent desk (paper trading)

Updated 2026-12-29 11:17 UTC. Runs so far: 228. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6042 | 31 | -143354.14 | -201647.66 |
| control | macro | 133 | 47 | -887.14 | -1540.3 |
| control | all | 6175 | 31 | -144241.28 | -203187.96 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: CLANK long at 9.589e-05, stop 7.6712e-05, target 0.000134246, opened 2026-12-29 10:01 UTC
- control: $1 long at 0.0008606, stop 0.00068848, target 0.00120484, opened 2026-12-29 10:07 UTC
- control: TAPP long at 0.000145, stop 0.000116, target 0.000203, opened 2026-12-29 10:38 UTC
- control: Punch long at 0.0008508, stop 0.00068064, target 0.00119112, opened 2026-12-29 11:05 UTC
- control: MALFOID long at 8.204e-05, stop 6.5632e-05, target 0.000114856, opened 2026-12-29 11:08 UTC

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

