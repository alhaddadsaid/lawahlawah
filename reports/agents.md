# Agent desk (paper trading)

Updated 2026-11-30 12:37 UTC. Runs so far: 150. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4092 | 31 | -100429.22 | -139823.28 |
| control | macro | 83 | 47 | 20.48 | -388.09 |
| control | all | 4175 | 31 | -100408.74 | -140211.37 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD long at 1.09099, stop 1.08997, target 1.09252, opened 2026-11-30 12:01 UTC
- control: DIGS long at 0.000301, stop 0.0002408, target 0.0004214, opened 2026-11-30 12:25 UTC
- control: ANTS long at 0.0001182, stop 9.456e-05, target 0.00016548, opened 2026-11-30 12:28 UTC
- control: CEO long at 0.0004201, stop 0.00033608, target 0.00058814, opened 2026-11-30 12:37 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-11-30 12:37 UTC control: OPENED CEO long at 0.0004201 (stop 0.00033608, target 0.00058814) - control: frozen v3 rules

