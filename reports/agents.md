# Agent desk (paper trading)

Updated 2026-12-20 23:53 UTC. Runs so far: 196. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5187 | 31 | -126398.89 | -176357.85 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5301 | 31 | -127316.34 | -177817.16 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: RATTLE long at 9.139e-05, stop 7.3112e-05, target 0.000127946, opened 2026-12-20 22:04 UTC
- control: OSTR long at 8.296e-05, stop 6.6368e-05, target 0.000116144, opened 2026-12-20 22:40 UTC
- control: RUNES long at 9.346e-05, stop 7.4768e-05, target 0.000130844, opened 2026-12-20 22:46 UTC
- control: KIN3TIQ long at 8.353e-05, stop 6.6824e-05, target 0.000116942, opened 2026-12-20 23:29 UTC
- control: GOOSE long at 0.0001016, stop 8.128e-05, target 0.00014224, opened 2026-12-20 23:53 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-20 23:53 UTC control: OPENED GOOSE long at 0.0001016 (stop 8.128e-05, target 0.00014224) - control: frozen v3 rules

