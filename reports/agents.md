# Agent desk (paper trading)

Updated 2026-12-20 21:46 UTC. Runs so far: 196. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5171 | 31 | -125827.02 | -175636.52 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5285 | 31 | -126744.47 | -177095.83 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: three long at 0.0006501, stop 0.00052008, target 0.00091014, opened 2026-12-20 19:51 UTC
- control: SENSE long at 0.0005097, stop 0.00040776, target 0.00071358, opened 2026-12-20 20:36 UTC
- control: RATTLE long at 0.0001162, stop 9.296e-05, target 0.00016268, opened 2026-12-20 20:48 UTC
- control: RUNES long at 0.0001775, stop 0.000142, target 0.0002485, opened 2026-12-20 21:03 UTC
- control: ETHCH long at 8.777e-05, stop 7.0216e-05, target 0.000122878, opened 2026-12-20 21:46 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-20 21:46 UTC control: OPENED ETHCH long at 8.777e-05 (stop 7.0216e-05, target 0.000122878) - control: frozen v3 rules

