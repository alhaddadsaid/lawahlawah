# Agent desk (paper trading)

Updated 2026-12-25 01:17 UTC. Runs so far: 211. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5565 | 31 | -135132.3 | -188744.25 |
| control | macro | 129 | 47 | -919.03 | -1543.87 |
| control | all | 5694 | 31 | -136051.33 | -190288.12 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: SA long at 0.0003146, stop 0.00025168, target 0.00044044, opened 2026-12-25 00:40 UTC
- control: KEKIUS long at 5.662e-05, stop 4.5296e-05, target 7.9268e-05, opened 2026-12-25 00:49 UTC
- control: JellyJelly long at 5.401e-05, stop 4.3208e-05, target 7.5614e-05, opened 2026-12-25 00:52 UTC
- control: JA long at 8.127e-05, stop 6.5016e-05, target 0.000113778, opened 2026-12-25 01:05 UTC
- control: KM long at 0.0005787, stop 0.00046296, target 0.00081018, opened 2026-12-25 01:14 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order JellyJelly REJECTED by guardrails: desk already has the maximum open positions

