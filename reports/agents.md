# Agent desk (paper trading)

Updated 2027-01-01 11:14 UTC. Runs so far: 238. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6319 | 31 | -149885.85 | -210852.93 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6457 | 31 | -151350.19 | -212995.66 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: SF long at 0.0001224, stop 9.792e-05, target 0.00017136, opened 2027-01-01 10:10 UTC
- control: pixel long at 0.000126, stop 0.0001008, target 0.0001764, opened 2027-01-01 10:50 UTC
- control: AGENT4 long at 6.72e-05, stop 5.376e-05, target 9.408e-05, opened 2027-01-01 10:53 UTC
- control: faucet long at 0.0001418, stop 0.00011344, target 0.00019852, opened 2027-01-01 11:05 UTC
- control: MARGARET long at 7.555e-05, stop 6.044e-05, target 0.00010577, opened 2027-01-01 11:14 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2027-01-01 11:14 UTC control: OPENED MARGARET long at 7.555e-05 (stop 6.044e-05, target 0.00010577) - control: frozen v3 rules

