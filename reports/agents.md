# Agent desk (paper trading)

Updated 2026-11-30 21:39 UTC. Runs so far: 151. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4098 | 31 | -100889.5 | -140333.31 |
| control | macro | 84 | 46 | -91.11 | -504.58 |
| control | all | 4182 | 31 | -100980.61 | -140837.89 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD short at 1.08873, stop 1.0898, target 1.08713, opened 2026-11-30 21:12 UTC
- control: DIGS long at 0.0003172, stop 0.00025376, target 0.00044408, opened 2026-11-30 21:18 UTC
- control: STEADY long at 0.0004812, stop 0.00038496, target 0.00067368, opened 2026-11-30 21:21 UTC
- control: Fortnite2 long at 0.0001023, stop 8.184e-05, target 0.00014322, opened 2026-11-30 21:30 UTC
- control: WINSTON long at 0.0001012, stop 8.096e-05, target 0.00014168, opened 2026-11-30 21:39 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-11-30 21:39 UTC control: OPENED WINSTON long at 0.0001012 (stop 8.096e-05, target 0.00014168) - control: frozen v3 rules

