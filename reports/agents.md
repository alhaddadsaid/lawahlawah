# Agent desk (paper trading)

Updated 2026-12-16 14:01 UTC. Runs so far: 179. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4805 | 31 | -117111.81 | -163390.92 |
| control | macro | 106 | 46 | -1034.71 | -1542.56 |
| control | all | 4911 | 32 | -118146.52 | -164933.48 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD long at 1.07055, stop 1.06973, target 1.07178, opened 2026-12-16 12:14 UTC
- control: Punch long at 0.00111, stop 0.000888, target 0.001554, opened 2026-12-16 12:41 UTC
- control: TETSUO long at 0.0002114, stop 0.00016912, target 0.00029596, opened 2026-12-16 13:30 UTC
- control: SAKURA  long at 0.0001362, stop 0.00010896, target 0.00019068, opened 2026-12-16 14:01 UTC
- control: GBPUSD short at 1.27636, stop 1.27779, target 1.27421, opened 2026-12-16 14:01 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-16 14:01 UTC control: OPENED SAKURA  long at 0.0001362 (stop 0.00010896, target 0.00019068) - control: frozen v3 rules
- 2026-12-16 14:01 UTC control: OPENED GBPUSD short at 1.27636 (stop 1.27779, target 1.27421) - control: random direction

