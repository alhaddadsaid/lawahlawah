# Agent desk (paper trading)

Updated 2026-12-25 13:54 UTC. Runs so far: 213. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5619 | 31 | -136863.07 | -190984.49 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 5749 | 31 | -137642.28 | -192395.81 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Grinch long at 0.0001387, stop 0.00011096, target 0.00019418, opened 2026-12-25 12:11 UTC
- control: Jesus long at 0.0001621, stop 0.00012968, target 0.00022694, opened 2026-12-25 12:32 UTC
- control: Eva long at 6.171e-05, stop 4.9368e-05, target 8.6394e-05, opened 2026-12-25 13:39 UTC
- control: KEKMAS long at 0.0001581, stop 0.00012648, target 0.00022134, opened 2026-12-25 13:42 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order Jesus REJECTED by guardrails: Jesus already open

