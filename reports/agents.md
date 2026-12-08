# Agent desk (paper trading)

Updated 2026-12-08 21:35 UTC. Runs so far: 167. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4502 | 31 | -110607.36 | -153945.58 |
| control | macro | 91 | 46 | -354.49 | -794.78 |
| control | all | 4593 | 31 | -110961.85 | -154740.36 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD short at 1.08684, stop 1.0879, target 1.08525, opened 2026-12-08 20:15 UTC
- control: Poppy long at 8.554e-05, stop 6.8432e-05, target 0.000119756, opened 2026-12-08 20:24 UTC
- control: QUBIT long at 7.219e-05, stop 5.7752e-05, target 0.000101066, opened 2026-12-08 20:53 UTC
- control: PsyopAnime long at 0.0005184, stop 0.00041472, target 0.00072576, opened 2026-12-08 21:06 UTC
- control: 401k long at 9.46e-05, stop 7.568e-05, target 0.00013244, opened 2026-12-08 21:35 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-08 21:35 UTC control: OPENED 401k long at 9.46e-05 (stop 7.568e-05, target 0.00013244) - control: frozen v3 rules

