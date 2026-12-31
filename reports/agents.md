# Agent desk (paper trading)

Updated 2026-12-31 07:56 UTC. Runs so far: 234. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6203 | 31 | -147427.75 | -207268.08 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6341 | 31 | -148892.09 | -209410.81 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: PNN long at 4.977e-05, stop 3.9816e-05, target 6.9678e-05, opened 2026-12-31 06:16 UTC
- control: mimbo long at 0.000138, stop 0.0001104, target 0.0001932, opened 2026-12-31 06:43 UTC
- control: Punch long at 0.001118, stop 0.0008944, target 0.0015652, opened 2026-12-31 07:26 UTC
- control: RAT long at 5.958e-05, stop 4.7664e-05, target 8.3412e-05, opened 2026-12-31 07:29 UTC
- control: $1 long at 0.001298, stop 0.0010384, target 0.0018172, opened 2026-12-31 07:50 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order Punch REJECTED by guardrails: desk already has the maximum open positions

