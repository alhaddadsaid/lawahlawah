# Agent desk (paper trading)

Updated 2026-12-18 19:10 UTC. Runs so far: 187. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4964 | 31 | -120063.18 | -167897.41 |
| control | macro | 113 | 47 | -796.21 | -1333.86 |
| control | all | 5077 | 31 | -120859.39 | -169231.27 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Huss long at 0.0001043, stop 8.344e-05, target 0.00014602, opened 2026-12-18 17:33 UTC
- control: CHEPE long at 6.449e-05, stop 5.1592e-05, target 9.0286e-05, opened 2026-12-18 18:16 UTC
- control: Punch long at 0.001272, stop 0.0010176, target 0.0017808, opened 2026-12-18 18:31 UTC
- control: EURUSD long at 1.06883, stop 1.06765, target 1.07061, opened 2026-12-18 19:01 UTC
- control: vibe long at 7.711e-05, stop 6.1688e-05, target 0.000107954, opened 2026-12-18 19:10 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-18 19:10 UTC control: OPENED vibe long at 7.711e-05 (stop 6.1688e-05, target 0.000107954) - control: frozen v3 rules

