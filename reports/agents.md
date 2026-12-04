# Agent desk (paper trading)

Updated 2026-12-04 08:55 UTC. Runs so far: 155. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4210 | 31 | -103825.83 | -144343.1 |
| control | macro | 87 | 46 | -439.16 | -866.73 |
| control | all | 4297 | 31 | -104264.99 | -145209.83 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: OPCAT long at 0.0001111, stop 8.888e-05, target 0.00015554, opened 2026-12-04 07:57 UTC
- control: Jordglob long at 7.256e-05, stop 5.8048e-05, target 0.000101584, opened 2026-12-04 08:00 UTC
- control: Jellykit long at 0.0001766, stop 0.00014128, target 0.00024724, opened 2026-12-04 08:22 UTC
- control: q/acc long at 5.382e-05, stop 4.3056e-05, target 7.5348e-05, opened 2026-12-04 08:49 UTC
- control: PQC long at 0.0003611, stop 0.00028888, target 0.00050554, opened 2026-12-04 08:52 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order Jordglob REJECTED by guardrails: desk already has the maximum open positions

