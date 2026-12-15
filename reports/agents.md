# Agent desk (paper trading)

Updated 2026-12-15 08:07 UTC. Runs so far: 177. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4762 | 31 | -115542.99 | -161421.32 |
| control | macro | 102 | 47 | -166.68 | -651.99 |
| control | all | 4864 | 32 | -115709.67 | -162073.31 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD long at 3721.2, stop 3707.48, target 3741.78, opened 2026-12-15 06:02 UTC
- control: LOOKSMAX long at 0.0002033, stop 0.00016264, target 0.00028462, opened 2026-12-15 06:24 UTC
- control: Punch long at 0.00116, stop 0.000928, target 0.001624, opened 2026-12-15 06:57 UTC
- control: BI long at 0.0001125, stop 9e-05, target 0.0001575, opened 2026-12-15 07:37 UTC
- control: BDOG long at 0.0001228, stop 9.824e-05, target 0.00017192, opened 2026-12-15 07:49 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order BI REJECTED by guardrails: desk already has the maximum open positions

