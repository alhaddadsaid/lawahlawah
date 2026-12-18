# Agent desk (paper trading)

Updated 2026-12-18 23:42 UTC. Runs so far: 188. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4986 | 31 | -121243.65 | -169273.24 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5100 | 31 | -122161.1 | -170732.55 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Achi long at 0.0001281, stop 0.00010248, target 0.00017934, opened 2026-12-18 22:17 UTC
- control: Worgl long at 7.473e-05, stop 5.9784e-05, target 0.000104622, opened 2026-12-18 23:12 UTC
- control: ATTENTION long at 9.425e-05, stop 7.54e-05, target 0.00013195, opened 2026-12-18 23:24 UTC
- control: CLANKER long at 0.0002152, stop 0.00017216, target 0.00030128, opened 2026-12-18 23:27 UTC
- control: TRD long at 7.771e-05, stop 6.2168e-05, target 0.000108794, opened 2026-12-18 23:36 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order AGI REJECTED by guardrails: desk already has the maximum open positions

