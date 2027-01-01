# Agent desk (paper trading)

Updated 2027-01-01 02:00 UTC. Runs so far: 237. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6278 | 31 | -148828.1 | -209401.76 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6416 | 31 | -150292.44 | -211544.49 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: 20267 long at 0.0001146, stop 9.168e-05, target 0.00016044, opened 2027-01-01 00:26 UTC
- control: Punch long at 0.0009456, stop 0.00075648, target 0.00132384, opened 2027-01-01 01:08 UTC
- control: GABL long at 5.746e-05, stop 4.5968e-05, target 8.0444e-05, opened 2027-01-01 01:51 UTC
- control: SF long at 8.432e-05, stop 6.7456e-05, target 0.000118048, opened 2027-01-01 02:00 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2027-01-01 02:00 UTC control: OPENED SF long at 8.432e-05 (stop 6.7456e-05, target 0.000118048) - control: frozen v3 rules
- control: order GOLD REJECTED by guardrails: GOLD market closed or data stale

