# Agent desk (paper trading)

Updated 2026-12-26 14:15 UTC. Runs so far: 217. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5743 | 31 | -139102.36 | -194438.21 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 5873 | 31 | -139881.57 | -195849.53 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: unpaid long at 6.774e-05, stop 5.4192e-05, target 9.4836e-05, opened 2026-12-26 13:53 UTC
- control: Pyon long at 0.0001025, stop 8.2e-05, target 0.0001435, opened 2026-12-26 13:56 UTC
- control: DEX long at 0.0001078, stop 8.624e-05, target 0.00015092, opened 2026-12-26 14:06 UTC
- control: SKYNETCAT long at 8.594e-05, stop 6.8752e-05, target 0.000120316, opened 2026-12-26 14:09 UTC
- control: JOB long at 0.0002342, stop 0.00018736, target 0.00032788, opened 2026-12-26 14:15 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-26 14:15 UTC control: OPENED JOB long at 0.0002342 (stop 0.00018736, target 0.00032788) - control: frozen v3 rules

