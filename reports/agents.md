# Agent desk (paper trading)

Updated 2026-12-06 19:18 UTC. Runs so far: 162. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4370 | 31 | -107949.43 | -150001.95 |
| control | macro | 88 | 45 | -541.65 | -971.32 |
| control | all | 4458 | 31 | -108491.08 | -150973.27 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: PQC long at 0.0001984, stop 0.00015872, target 0.00027776, opened 2026-12-06 17:23 UTC
- control: HKR long at 0.000118, stop 9.44e-05, target 0.0001652, opened 2026-12-06 18:14 UTC
- control: Jesus long at 0.0001694, stop 0.00013552, target 0.00023716, opened 2026-12-06 18:17 UTC
- control: P=NIS long at 0.0001482, stop 0.00011856, target 0.00020748, opened 2026-12-06 19:05 UTC
- control: SOL2.0 long at 0.0001007, stop 8.056e-05, target 0.00014098, opened 2026-12-06 19:18 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-06 19:18 UTC control: OPENED SOL2.0 long at 0.0001007 (stop 8.056e-05, target 0.00014098) - control: frozen v3 rules

