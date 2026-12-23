# Agent desk (paper trading)

Updated 2026-12-23 17:38 UTC. Runs so far: 206. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5423 | 31 | -132787.42 | -185003.14 |
| control | macro | 127 | 46 | -913.53 | -1527.74 |
| control | all | 5550 | 31 | -133700.95 | -186530.88 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: ROBO long at 8.82e-05, stop 7.056e-05, target 0.00012348, opened 2026-12-23 16:07 UTC
- control: Grinch long at 0.000158, stop 0.0001264, target 0.0002212, opened 2026-12-23 17:11 UTC
- control: ZMAS long at 9.068e-05, stop 7.2544e-05, target 0.000126952, opened 2026-12-23 17:29 UTC
- control: SAPLING long at 0.001008, stop 0.0008064, target 0.0014112, opened 2026-12-23 17:32 UTC
- control: Witch long at 5.044e-05, stop 4.0352e-05, target 7.0616e-05, opened 2026-12-23 17:38 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-23 17:38 UTC control: OPENED Witch long at 5.044e-05 (stop 4.0352e-05, target 7.0616e-05) - control: frozen v3 rules

