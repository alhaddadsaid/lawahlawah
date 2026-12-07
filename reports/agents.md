# Agent desk (paper trading)

Updated 2026-12-07 01:42 UTC. Runs so far: 163. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4406 | 31 | -108419.84 | -150829.51 |
| control | macro | 88 | 45 | -541.65 | -971.32 |
| control | all | 4494 | 31 | -108961.49 | -151800.83 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: HKR long at 7.869e-05, stop 6.2952e-05, target 0.000110166, opened 2026-12-07 00:32 UTC
- control: TEST long at 7.531e-05, stop 6.0248e-05, target 0.000105434, opened 2026-12-07 01:17 UTC
- control: LAURA long at 0.0001416, stop 0.00011328, target 0.00019824, opened 2026-12-07 01:21 UTC
- control: Cockroach long at 7.546e-05, stop 6.0368e-05, target 0.000105644, opened 2026-12-07 01:36 UTC
- control: P=NIS long at 6.448e-05, stop 5.1584e-05, target 9.0272e-05, opened 2026-12-07 01:42 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-07 01:42 UTC control: OPENED P=NIS long at 6.448e-05 (stop 5.1584e-05, target 9.0272e-05) - control: frozen v3 rules

