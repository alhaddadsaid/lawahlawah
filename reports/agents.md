# Agent desk (paper trading)

Updated 2026-12-07 11:00 UTC. Runs so far: 164. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4431 | 31 | -108888.2 | -151542.28 |
| control | macro | 89 | 45 | -643.89 | -1075.68 |
| control | all | 4520 | 31 | -109532.09 | -152617.96 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Jesus long at 9.929e-05, stop 7.9432e-05, target 0.000139006, opened 2026-12-07 10:05 UTC
- control: CALLOOOR long at 0.0001928, stop 0.00015424, target 0.00026992, opened 2026-12-07 10:26 UTC
- control: STC long at 7.682e-05, stop 6.1456e-05, target 0.000107548, opened 2026-12-07 10:38 UTC
- control: LAURA long at 0.0001441, stop 0.00011528, target 0.00020174, opened 2026-12-07 10:54 UTC
- control: EURUSD short at 1.08707, stop 1.08803, target 1.08564, opened 2026-12-07 11:00 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order STC REJECTED by guardrails: STC already open
- 2026-12-07 11:00 UTC control: OPENED EURUSD short at 1.08707 (stop 1.08803, target 1.08564) - control: random direction

