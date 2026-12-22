# Agent desk (paper trading)

Updated 2026-12-22 23:49 UTC. Runs so far: 203. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5352 | 31 | -130595.98 | -182139.68 |
| control | macro | 125 | 46 | -1192.82 | -1793.08 |
| control | all | 5477 | 31 | -131788.8 | -183932.76 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GBPUSD short at 1.27913, stop 1.28049, target 1.27709, opened 2026-12-22 16:00 UTC
- control: CLANKER long at 8.112e-05, stop 6.4896e-05, target 0.000113568, opened 2026-12-22 23:31 UTC
- control: OBLIT long at 0.0001404, stop 0.00011232, target 0.00019656, opened 2026-12-22 23:34 UTC
- control: ROBO long at 0.0003379, stop 0.00027032, target 0.00047306, opened 2026-12-22 23:40 UTC
- control: KISHU long at 7.832e-05, stop 6.2656e-05, target 0.000109648, opened 2026-12-22 23:49 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-22 23:49 UTC control: OPENED KISHU long at 7.832e-05 (stop 6.2656e-05, target 0.000109648) - control: frozen v3 rules

