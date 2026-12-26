# Agent desk (paper trading)

Updated 2026-12-26 03:53 UTC. Runs so far: 215. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5688 | 31 | -138253.54 | -193047.02 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 5818 | 31 | -139032.75 | -194458.34 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: JOB long at 0.0003347, stop 0.00026776, target 0.00046858, opened 2026-12-26 03:20 UTC
- control: SANT long at 0.0001106, stop 8.848e-05, target 0.00015484, opened 2026-12-26 03:44 UTC
- control: JESUS long at 0.0001333, stop 0.00010664, target 0.00018662, opened 2026-12-26 03:47 UTC
- control: Pepe++ long at 8.624e-05, stop 6.8992e-05, target 0.000120736, opened 2026-12-26 03:50 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order JOB REJECTED by guardrails: JOB already open

