# Agent desk (paper trading)

Updated 2026-12-22 13:40 UTC. Runs so far: 202. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5309 | 31 | -129356.06 | -180490.49 |
| control | macro | 125 | 46 | -1192.82 | -1793.08 |
| control | all | 5434 | 31 | -130548.88 | -182283.57 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: OBLIT long at 0.000131, stop 0.0001048, target 0.0001834, opened 2026-12-22 12:27 UTC
- control: Rizzmas long at 6.522e-07, stop 5.2176e-07, target 9.1308e-07, opened 2026-12-22 12:33 UTC
- control: pwease long at 0.001676, stop 0.0013408, target 0.0023464, opened 2026-12-22 12:42 UTC
- control: Grinch long at 0.0001024, stop 8.192e-05, target 0.00014336, opened 2026-12-22 13:28 UTC
- control: GENESIS long at 5.353e-05, stop 4.2824e-05, target 7.4942e-05, opened 2026-12-22 13:40 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-22 13:40 UTC control: OPENED GENESIS long at 5.353e-05 (stop 4.2824e-05, target 7.4942e-05) - control: frozen v3 rules

