# Agent desk (paper trading)

Updated 2026-12-24 03:17 UTC. Runs so far: 208. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5475 | 31 | -134115.51 | -186830.48 |
| control | macro | 128 | 47 | -772.29 | -1391.76 |
| control | all | 5603 | 31 | -134887.8 | -188222.24 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: DOUGH long at 8.241e-05, stop 6.5928e-05, target 0.000115374, opened 2026-12-24 02:09 UTC
- control: Grinch long at 0.000116, stop 9.28e-05, target 0.0001624, opened 2026-12-24 03:01 UTC
- control: Ladder long at 0.0001002, stop 8.016e-05, target 0.00014028, opened 2026-12-24 03:08 UTC
- control: GRINCH long at 0.0001248, stop 9.984e-05, target 0.00017472, opened 2026-12-24 03:17 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-24 03:17 UTC control: OPENED GRINCH long at 0.0001248 (stop 9.984e-05, target 0.00017472) - control: frozen v3 rules

