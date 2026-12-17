# Agent desk (paper trading)

Updated 2026-12-17 16:35 UTC. Runs so far: 183. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4875 | 31 | -118374.37 | -165339.08 |
| control | macro | 111 | 47 | -833.51 | -1362.86 |
| control | all | 4986 | 32 | -119207.88 | -166701.94 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Punch long at 0.0009509, stop 0.00076072, target 0.00133126, opened 2026-12-17 15:19 UTC
- control: ASSTRA long at 0.0001596, stop 0.00012768, target 0.00022344, opened 2026-12-17 16:26 UTC
- control: GOLD short at 3695.1, stop 3707.07, target 3677.14, opened 2026-12-17 16:26 UTC
- control: Achi long at 0.0001398, stop 0.00011184, target 0.00019572, opened 2026-12-17 16:29 UTC
- control: Popcat long at 5.828e-05, stop 4.6624e-05, target 8.1592e-05, opened 2026-12-17 16:32 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order Impeach REJECTED by guardrails: desk already has the maximum open positions

