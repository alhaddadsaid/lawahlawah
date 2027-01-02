# Agent desk (paper trading)

Updated 2027-01-02 00:35 UTC. Runs so far: 240. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6390 | 31 | -152007.65 | -213648.53 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6528 | 31 | -153471.99 | -215791.26 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: faucet long at 7.589e-05, stop 6.0712e-05, target 0.000106246, opened 2027-01-01 23:25 UTC
- control: MARGARET long at 5.517e-05, stop 4.4136e-05, target 7.7238e-05, opened 2027-01-01 23:43 UTC
- control: 2027 long at 0.0001678, stop 0.00013424, target 0.00023492, opened 2027-01-02 00:16 UTC
- control: pixel long at 0.0001204, stop 9.632e-05, target 0.00016856, opened 2027-01-02 00:19 UTC
- control: Monitor long at 7.427e-05, stop 5.9416e-05, target 0.000103978, opened 2027-01-02 00:32 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order FFD REJECTED by guardrails: desk already has the maximum open positions

