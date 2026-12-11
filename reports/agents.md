# Agent desk (paper trading)

Updated 2026-12-11 23:11 UTC. Runs so far: 172. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4638 | 31 | -113056.09 | -157726.43 |
| control | macro | 99 | 46 | -241.16 | -711.83 |
| control | all | 4737 | 32 | -113297.25 | -158438.26 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD long at 1.07852, stop 1.07721, target 1.08047, opened 2026-12-11 21:00 UTC
- control: QEPE long at 0.0002569, stop 0.00020552, target 0.00035966, opened 2026-12-11 21:15 UTC
- control: Aliens long at 0.0001801, stop 0.00014408, target 0.00025214, opened 2026-12-11 22:10 UTC
- control: Ape long at 7.069e-05, stop 5.6552e-05, target 9.8966e-05, opened 2026-12-11 23:05 UTC
- control: METH long at 6.144e-05, stop 4.9152e-05, target 8.6016e-05, opened 2026-12-11 23:11 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-11 23:11 UTC control: OPENED METH long at 6.144e-05 (stop 4.9152e-05, target 8.6016e-05) - control: frozen v3 rules

