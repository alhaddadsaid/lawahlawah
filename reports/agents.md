# Agent desk (paper trading)

Updated 2026-12-19 10:00 UTC. Runs so far: 190. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5030 | 31 | -122559.25 | -171006.37 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5144 | 31 | -123476.7 | -172465.68 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Punch long at 0.001235, stop 0.000988, target 0.001729, opened 2026-12-19 08:24 UTC
- control: three long at 0.00065, stop 0.00052, target 0.00091, opened 2026-12-19 08:33 UTC
- control: NOAH long at 0.001337, stop 0.0010696, target 0.0018718, opened 2026-12-19 09:08 UTC
- control: CLANKER long at 9.725e-05, stop 7.78e-05, target 0.00013615, opened 2026-12-19 09:26 UTC
- control: Santa long at 0.0001087, stop 8.696e-05, target 0.00015218, opened 2026-12-19 09:39 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order Punch REJECTED by guardrails: desk already has the maximum open positions
- control: order GBPUSD REJECTED by guardrails: desk already has the maximum open positions

