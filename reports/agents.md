# Agent desk (paper trading)

Updated 2026-12-01 15:02 UTC. Runs so far: 152. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4147 | 31 | -102285.37 | -142195.98 |
| control | macro | 86 | 45 | -586.64 | -1011.7 |
| control | all | 4233 | 31 | -102872.01 | -143207.68 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: WINSTON long at 0.000125, stop 0.0001, target 0.000175, opened 2026-12-01 13:13 UTC
- control: FIONA long at 0.0003389, stop 0.00027112, target 0.00047446, opened 2026-12-01 13:22 UTC
- control: BAG long at 5.218e-05, stop 4.1744e-05, target 7.3052e-05, opened 2026-12-01 14:35 UTC
- control: FIGHT long at 0.0001919, stop 0.00015352, target 0.00026866, opened 2026-12-01 14:41 UTC
- control: STEADY long at 0.0003646, stop 0.00029168, target 0.00051044, opened 2026-12-01 14:59 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order FIGHT REJECTED by guardrails: desk already has the maximum open positions
- control: order GOLD REJECTED by guardrails: desk already has the maximum open positions

