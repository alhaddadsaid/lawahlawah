# Agent desk (paper trading)

Updated 2026-12-27 23:54 UTC. Runs so far: 223. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5906 | 31 | -141055.19 | -198012.75 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 6036 | 31 | -141834.4 | -199424.07 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: JOB long at 0.0001579, stop 0.00012632, target 0.00022106, opened 2026-12-27 22:05 UTC
- control: 2027 long at 0.0001026, stop 8.208e-05, target 0.00014364, opened 2026-12-27 22:41 UTC
- control: $1 long at 0.0009011, stop 0.00072088, target 0.00126154, opened 2026-12-27 23:18 UTC
- control: CLARK long at 0.0001326, stop 0.00010608, target 0.00018564, opened 2026-12-27 23:51 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order $1 REJECTED by guardrails: $1 already open

