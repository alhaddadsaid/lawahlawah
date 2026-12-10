# Agent desk (paper trading)

Updated 2026-12-10 11:34 UTC. Runs so far: 170. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4590 | 31 | -111677.14 | -155890.5 |
| control | macro | 95 | 46 | -310.64 | -769.73 |
| control | all | 4685 | 31 | -111987.78 | -156660.23 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: NEURABOOK long at 6.056e-05, stop 4.8448e-05, target 8.4784e-05, opened 2026-12-10 11:16 UTC
- control: TAPPR long at 6.776e-05, stop 5.4208e-05, target 9.4864e-05, opened 2026-12-10 11:28 UTC
- control: Punch long at 0.0006625, stop 0.00053, target 0.0009275, opened 2026-12-10 11:31 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order NEURABOOK REJECTED by guardrails: NEURABOOK already open

