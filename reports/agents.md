# Agent desk (paper trading)

Updated 2026-12-20 06:01 UTC. Runs so far: 193. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5121 | 31 | -124703.0 | -174028.48 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5235 | 31 | -125620.45 | -175487.79 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Jesus long at 0.0001608, stop 0.00012864, target 0.00022512, opened 2026-12-20 04:59 UTC
- control: WHOSRIGHT long at 8.698e-05, stop 6.9584e-05, target 0.000121772, opened 2026-12-20 05:09 UTC
- control: LOLCOIN long at 5.357e-05, stop 4.2856e-05, target 7.4998e-05, opened 2026-12-20 05:48 UTC
- control: JIMMY long at 0.0002042, stop 0.00016336, target 0.00028588, opened 2026-12-20 05:51 UTC
- control: SANTARALLY long at 0.0001009, stop 8.072e-05, target 0.00014126, opened 2026-12-20 06:01 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-20 06:01 UTC control: OPENED SANTARALLY long at 0.0001009 (stop 8.072e-05, target 0.00014126) - control: frozen v3 rules

