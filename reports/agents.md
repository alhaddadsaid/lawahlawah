# Agent desk (paper trading)

Updated 2026-12-16 04:49 UTC. Runs so far: 178. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4785 | 31 | -116480.54 | -162570.74 |
| control | macro | 105 | 47 | -245.43 | -747.04 |
| control | all | 4890 | 32 | -116725.97 | -163317.78 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Zach long at 0.0001366, stop 0.00010928, target 0.00019124, opened 2026-12-16 03:11 UTC
- control: GBPUSD long at 1.28231, stop 1.28135, target 1.28376, opened 2026-12-16 04:00 UTC
- control: Punch long at 0.001054, stop 0.0008432, target 0.0014756, opened 2026-12-16 04:03 UTC
- control: Albert long at 0.0002032, stop 0.00016256, target 0.00028448, opened 2026-12-16 04:49 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-16 04:49 UTC control: OPENED Albert long at 0.0002032 (stop 0.00016256, target 0.00028448) - control: frozen v3 rules

