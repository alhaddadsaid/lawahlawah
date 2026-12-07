# Agent desk (paper trading)

Updated 2026-12-07 00:53 UTC. Runs so far: 163. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4401 | 31 | -108291.2 | -150652.88 |
| control | macro | 88 | 45 | -541.65 | -971.32 |
| control | all | 4489 | 31 | -108832.85 | -151624.2 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: P=NIS long at 7.318e-05, stop 5.8544e-05, target 0.000102452, opened 2026-12-06 23:37 UTC
- control: TEST long at 9.968e-05, stop 7.9744e-05, target 0.000139552, opened 2026-12-06 23:40 UTC
- control: HKR long at 7.869e-05, stop 6.2952e-05, target 0.000110166, opened 2026-12-07 00:32 UTC
- control: IRL long at 8.308e-05, stop 6.6464e-05, target 0.000116312, opened 2026-12-07 00:47 UTC
- control: SAT long at 7.797e-05, stop 6.2376e-05, target 0.000109158, opened 2026-12-07 00:50 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order Cockroach REJECTED by guardrails: desk already has the maximum open positions

