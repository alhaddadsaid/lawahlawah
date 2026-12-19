# Agent desk (paper trading)

Updated 2026-12-19 16:18 UTC. Runs so far: 191. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5053 | 31 | -122847.13 | -171522.76 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5167 | 31 | -123764.58 | -172982.07 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Achi long at 0.0001692, stop 0.00013536, target 0.00023688, opened 2026-12-19 14:53 UTC
- control: Matrioshka long at 0.0001375, stop 0.00011, target 0.0001925, opened 2026-12-19 15:06 UTC
- control: Santa long at 0.0001228, stop 9.824e-05, target 0.00017192, opened 2026-12-19 15:30 UTC
- control: Punch long at 0.001071, stop 0.0008568, target 0.0014994, opened 2026-12-19 16:09 UTC
- control: CatFi long at 0.0001176, stop 9.408e-05, target 0.00016464, opened 2026-12-19 16:18 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-19 16:18 UTC control: OPENED CatFi long at 0.0001176 (stop 9.408e-05, target 0.00016464) - control: frozen v3 rules

