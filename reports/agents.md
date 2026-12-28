# Agent desk (paper trading)

Updated 2026-12-28 18:27 UTC. Runs so far: 226. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5977 | 31 | -142252.6 | -199907.7 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 6107 | 31 | -143031.81 | -201319.02 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD short at 3610.7, stop 3622.98, target 3592.28, opened 2026-12-28 16:16 UTC
- control: $1 long at 0.0007751, stop 0.00062008, target 0.00108514, opened 2026-12-28 16:31 UTC
- control: CTO long at 7.197e-05, stop 5.7576e-05, target 0.000100758, opened 2026-12-28 16:40 UTC
- control: SI long at 0.0001245, stop 9.96e-05, target 0.0001743, opened 2026-12-28 17:45 UTC
- control: PERC long at 8.283e-05, stop 6.6264e-05, target 0.000115962, opened 2026-12-28 18:27 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-28 18:27 UTC control: OPENED PERC long at 8.283e-05 (stop 6.6264e-05, target 0.000115962) - control: frozen v3 rules

