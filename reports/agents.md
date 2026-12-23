# Agent desk (paper trading)

Updated 2026-12-23 04:44 UTC. Runs so far: 204. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5368 | 31 | -131197.83 | -182890.19 |
| control | macro | 127 | 46 | -913.53 | -1527.74 |
| control | all | 5495 | 31 | -132111.36 | -184417.93 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: RYOSHI  long at 7.503e-05, stop 6.0024e-05, target 0.000105042, opened 2026-12-23 04:11 UTC
- control: Pilly long at 0.0002561, stop 0.00020488, target 0.00035854, opened 2026-12-23 04:14 UTC
- control: Goonman long at 5.318e-05, stop 4.2544e-05, target 7.4452e-05, opened 2026-12-23 04:17 UTC
- control: zANT long at 0.0001219, stop 9.752e-05, target 0.00017066, opened 2026-12-23 04:20 UTC
- control: ZEPE long at 7.414e-05, stop 5.9312e-05, target 0.000103796, opened 2026-12-23 04:44 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-23 04:44 UTC control: OPENED ZEPE long at 7.414e-05 (stop 5.9312e-05, target 0.000103796) - control: frozen v3 rules

