# Agent desk (paper trading)

Updated 2026-11-29 20:37 UTC. Runs so far: 148. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4041 | 31 | -99795.75 | -138683.01 |
| control | macro | 83 | 47 | 20.48 | -388.09 |
| control | all | 4124 | 31 | -99775.27 | -139071.1 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Artcoin long at 9.41e-05, stop 7.528e-05, target 0.00013174, opened 2026-11-29 20:06 UTC
- control: PAID long at 0.001057, stop 0.0008456, target 0.0014798, opened 2026-11-29 20:12 UTC
- control: CEO long at 0.0004168, stop 0.00033344, target 0.00058352, opened 2026-11-29 20:31 UTC
- control: GROKTIMUS long at 7.808e-05, stop 6.2464e-05, target 0.000109312, opened 2026-11-29 20:37 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-11-29 20:37 UTC control: OPENED GROKTIMUS long at 7.808e-05 (stop 6.2464e-05, target 0.000109312) - control: frozen v3 rules

