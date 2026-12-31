# Agent desk (paper trading)

Updated 2026-12-31 23:01 UTC. Runs so far: 236. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6260 | 31 | -148276.79 | -208679.96 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6398 | 31 | -149741.13 | -210822.69 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: RAT long at 0.000105, stop 8.4e-05, target 0.000147, opened 2026-12-31 21:03 UTC
- control: Katniss long at 5.797e-05, stop 4.6376e-05, target 8.1158e-05, opened 2026-12-31 21:33 UTC
- control: Cheese long at 8.339e-05, stop 6.6712e-05, target 0.000116746, opened 2026-12-31 22:43 UTC
- control: Optimi long at 0.0001074, stop 8.592e-05, target 0.00015036, opened 2026-12-31 23:01 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-31 23:01 UTC control: OPENED Optimi long at 0.0001074 (stop 8.592e-05, target 0.00015036) - control: frozen v3 rules
- control: order EURUSD REJECTED by guardrails: EURUSD market closed or data stale

