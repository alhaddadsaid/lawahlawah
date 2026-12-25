# Agent desk (paper trading)

Updated 2026-12-25 02:06 UTC. Runs so far: 211. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5569 | 31 | -135230.55 | -188880.99 |
| control | macro | 129 | 47 | -919.03 | -1543.87 |
| control | all | 5698 | 31 | -136149.58 | -190424.86 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: KM long at 0.0005787, stop 0.00046296, target 0.00081018, opened 2026-12-25 01:14 UTC
- control: SANTAKEK long at 0.0005747, stop 0.00045976, target 0.00080458, opened 2026-12-25 01:50 UTC
- control: Ladder long at 0.0001003, stop 8.024e-05, target 0.00014042, opened 2026-12-25 01:57 UTC
- control: EURUSD long at 1.07043, stop 1.06975, target 1.07147, opened 2026-12-25 02:00 UTC
- control: COINCHAIN long at 8.52e-05, stop 6.816e-05, target 0.00011928, opened 2026-12-25 02:06 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-25 02:06 UTC control: OPENED COINCHAIN long at 8.52e-05 (stop 6.816e-05, target 0.00011928) - control: frozen v3 rules

