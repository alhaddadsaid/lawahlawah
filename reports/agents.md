# Agent desk (paper trading)

Updated 2026-12-25 08:12 UTC. Runs so far: 212. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5590 | 31 | -136059.71 | -189904.29 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 5720 | 31 | -136838.92 | -191315.61 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: JESUS long at 9.622e-05, stop 7.6976e-05, target 0.000134708, opened 2026-12-25 06:32 UTC
- control: three long at 0.0007737, stop 0.00061896, target 0.00108318, opened 2026-12-25 07:24 UTC
- control: KM long at 0.0005915, stop 0.0004732, target 0.0008281, opened 2026-12-25 08:00 UTC
- control: Grinch long at 0.0001699, stop 0.00013592, target 0.00023786, opened 2026-12-25 08:06 UTC
- control: ULTRON long at 0.0001044, stop 8.352e-05, target 0.00014616, opened 2026-12-25 08:12 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-25 08:12 UTC control: OPENED ULTRON long at 0.0001044 (stop 8.352e-05, target 0.00014616) - control: frozen v3 rules

