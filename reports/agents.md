# Agent desk (paper trading)

Updated 2026-12-10 10:33 UTC. Runs so far: 170. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4586 | 31 | -111690.45 | -155862.44 |
| control | macro | 94 | 46 | -454.6 | -910.06 |
| control | all | 4680 | 31 | -112145.05 | -156772.5 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GBPUSD short at 1.30496, stop 1.30661, target 1.30247, opened 2026-12-10 00:01 UTC
- control: Jesus long at 0.0001178, stop 9.424e-05, target 0.00016492, opened 2026-12-10 09:23 UTC
- control: LIANG long at 0.0001155, stop 9.24e-05, target 0.0001617, opened 2026-12-10 09:32 UTC
- control: Punch long at 0.0004543, stop 0.00036344, target 0.00063602, opened 2026-12-10 10:06 UTC
- control: NEURABOOK long at 7.946e-05, stop 6.3568e-05, target 0.000111244, opened 2026-12-10 10:33 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-10 10:33 UTC control: OPENED NEURABOOK long at 7.946e-05 (stop 6.3568e-05, target 0.000111244) - control: frozen v3 rules

