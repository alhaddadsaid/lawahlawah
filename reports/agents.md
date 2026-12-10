# Agent desk (paper trading)

Updated 2026-12-10 02:06 UTC. Runs so far: 169. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4576 | 31 | -111701.3 | -155770.45 |
| control | macro | 93 | 46 | -312.25 | -764.48 |
| control | all | 4669 | 31 | -112013.55 | -156534.93 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GBPUSD short at 1.30496, stop 1.30661, target 1.30247, opened 2026-12-10 00:01 UTC
- control: Punch long at 0.0002995, stop 0.0002396, target 0.0004193, opened 2026-12-10 00:22 UTC
- control: DEADFRESH long at 7.475e-05, stop 5.98e-05, target 0.00010465, opened 2026-12-10 02:00 UTC
- control: EURUSD long at 1.08873, stop 1.08719, target 1.09105, opened 2026-12-10 02:00 UTC
- control: SHRINCS long at 8.742e-05, stop 6.9936e-05, target 0.000122388, opened 2026-12-10 02:06 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-10 02:06 UTC control: OPENED SHRINCS long at 8.742e-05 (stop 6.9936e-05, target 0.000122388) - control: frozen v3 rules

