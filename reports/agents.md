# Agent desk (paper trading)

Updated 2026-12-23 18:55 UTC. Runs so far: 206. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5433 | 31 | -133368.76 | -185672.13 |
| control | macro | 127 | 46 | -913.53 | -1527.74 |
| control | all | 5560 | 31 | -134282.29 | -187199.87 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Grinch long at 0.000158, stop 0.0001264, target 0.0002212, opened 2026-12-23 17:11 UTC
- control: SAPLING long at 0.001008, stop 0.0008064, target 0.0014112, opened 2026-12-23 17:32 UTC
- control: KEKIUS long at 0.0002348, stop 0.00018784, target 0.00032872, opened 2026-12-23 18:52 UTC
- control: KM long at 0.0001615, stop 0.0001292, target 0.0002261, opened 2026-12-23 18:55 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-23 18:55 UTC control: OPENED KM long at 0.0001615 (stop 0.0001292, target 0.0002261) - control: frozen v3 rules

