# Agent desk (paper trading)

Updated 2026-12-28 05:39 UTC. Runs so far: 224. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5936 | 31 | -141716.44 | -198964.76 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 6066 | 31 | -142495.65 | -200376.08 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: JOB long at 9.533e-05, stop 7.6264e-05, target 0.000133462, opened 2026-12-28 04:08 UTC
- control: LOOKSMAX long at 0.0002843, stop 0.00022744, target 0.00039802, opened 2026-12-28 04:36 UTC
- control: PERC long at 0.0001198, stop 9.584e-05, target 0.00016772, opened 2026-12-28 05:00 UTC
- control: TAPP long at 0.0001523, stop 0.00012184, target 0.00021322, opened 2026-12-28 05:03 UTC
- control: Hedwig long at 0.0001257, stop 0.00010056, target 0.00017598, opened 2026-12-28 05:39 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-28 05:39 UTC control: OPENED Hedwig long at 0.0001257 (stop 0.00010056, target 0.00017598) - control: frozen v3 rules

