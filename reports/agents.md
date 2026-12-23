# Agent desk (paper trading)

Updated 2026-12-23 09:54 UTC. Runs so far: 205. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5388 | 31 | -131628.55 | -183515.01 |
| control | macro | 127 | 46 | -913.53 | -1527.74 |
| control | all | 5515 | 31 | -132542.08 | -185042.75 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Punch long at 0.0007051, stop 0.00056408, target 0.00098714, opened 2026-12-23 08:10 UTC
- control: RYOSHI  long at 0.0001159, stop 9.272e-05, target 0.00016226, opened 2026-12-23 08:35 UTC
- control: ROBO long at 0.0001556, stop 0.00012448, target 0.00021784, opened 2026-12-23 09:14 UTC
- control: DOUGH long at 5.849e-05, stop 4.6792e-05, target 8.1886e-05, opened 2026-12-23 09:17 UTC
- control: Wifmas long at 8.225e-05, stop 6.58e-05, target 0.00011515, opened 2026-12-23 09:30 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order ROBO REJECTED by guardrails: desk already has the maximum open positions

