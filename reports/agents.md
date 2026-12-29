# Agent desk (paper trading)

Updated 2026-12-29 08:14 UTC. Runs so far: 228. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6028 | 31 | -142911.8 | -201073.07 |
| control | macro | 133 | 47 | -887.14 | -1540.3 |
| control | all | 6161 | 31 | -143798.94 | -202613.37 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: FUDEL long at 5.914e-05, stop 4.7312e-05, target 8.2796e-05, opened 2026-12-29 06:41 UTC
- control: $1 long at 0.0009299, stop 0.00074392, target 0.00130186, opened 2026-12-29 08:05 UTC
- control: MOLLOP long at 5.387e-05, stop 4.3096e-05, target 7.5418e-05, opened 2026-12-29 08:11 UTC
- control: CLANK long at 0.0001092, stop 8.736e-05, target 0.00015288, opened 2026-12-29 08:14 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-29 08:14 UTC control: OPENED CLANK long at 0.0001092 (stop 8.736e-05, target 0.00015288) - control: frozen v3 rules

