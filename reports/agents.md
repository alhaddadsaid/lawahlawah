# Agent desk (paper trading)

Updated 2026-12-28 17:02 UTC. Runs so far: 226. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5974 | 31 | -142105.24 | -199733.35 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 6104 | 31 | -142884.45 | -201144.67 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD short at 3610.7, stop 3622.98, target 3592.28, opened 2026-12-28 16:16 UTC
- control: LOOKSMAX long at 0.0002312, stop 0.00018496, target 0.00032368, opened 2026-12-28 16:19 UTC
- control: $1 long at 0.0007751, stop 0.00062008, target 0.00108514, opened 2026-12-28 16:31 UTC
- control: CTO long at 7.197e-05, stop 5.7576e-05, target 0.000100758, opened 2026-12-28 16:40 UTC
- control: PERC long at 0.0001288, stop 0.00010304, target 0.00018032, opened 2026-12-28 16:59 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order $1 REJECTED by guardrails: desk already has the maximum open positions
- control: order GOLD REJECTED by guardrails: desk already has the maximum open positions

