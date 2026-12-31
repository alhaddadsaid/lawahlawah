# Agent desk (paper trading)

Updated 2026-12-31 05:03 UTC. Runs so far: 234. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6192 | 31 | -147035.8 | -206773.36 |
| control | macro | 137 | 45 | -1351.41 | -2025.34 |
| control | all | 6329 | 31 | -148387.21 | -208798.7 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GBPUSD long at 1.26995, stop 1.26861, target 1.27197, opened 2026-12-30 21:01 UTC
- control: mimbo long at 0.0001202, stop 9.616e-05, target 0.00016828, opened 2026-12-31 04:30 UTC
- control: Punch long at 0.00123, stop 0.000984, target 0.001722, opened 2026-12-31 04:57 UTC
- control: PNN long at 7.41e-05, stop 5.928e-05, target 0.00010374, opened 2026-12-31 05:00 UTC
- control: LUDLOW long at 9.683e-05, stop 7.7464e-05, target 0.000135562, opened 2026-12-31 05:03 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-31 05:03 UTC control: OPENED LUDLOW long at 9.683e-05 (stop 7.7464e-05, target 0.000135562) - control: frozen v3 rules

