# Agent desk (paper trading)

Updated 2026-12-22 07:05 UTC. Runs so far: 201. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5296 | 31 | -128955.83 | -179967.19 |
| control | macro | 121 | 47 | -706.06 | -1283.78 |
| control | all | 5417 | 31 | -129661.89 | -181250.97 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: SLOP long at 8.25e-05, stop 6.6e-05, target 0.0001155, opened 2026-12-22 05:06 UTC
- control: GOLD long at 3618.9, stop 3607.81, target 3635.54, opened 2026-12-22 06:01 UTC
- control: testicle long at 0.0004769, stop 0.00038152, target 0.00066766, opened 2026-12-22 06:07 UTC
- control: GBPUSD short at 1.27509, stop 1.27604, target 1.27366, opened 2026-12-22 07:02 UTC
- control: oli long at 7.018e-05, stop 5.6144e-05, target 9.8252e-05, opened 2026-12-22 07:05 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-22 07:05 UTC control: OPENED oli long at 7.018e-05 (stop 5.6144e-05, target 9.8252e-05) - control: frozen v3 rules

