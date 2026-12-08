# Agent desk (paper trading)

Updated 2026-12-08 00:02 UTC. Runs so far: 165. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4453 | 31 | -109432.9 | -152298.65 |
| control | macro | 89 | 45 | -643.89 | -1075.68 |
| control | all | 4542 | 31 | -110076.79 | -153374.33 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD short at 1.08707, stop 1.08803, target 1.08564, opened 2026-12-07 11:00 UTC
- control: BITCOINER long at 0.000131, stop 0.0001048, target 0.0001834, opened 2026-12-07 22:13 UTC
- control: SANTAHAT long at 0.0001299, stop 0.00010392, target 0.00018186, opened 2026-12-07 23:07 UTC
- control: AXOLOTL long at 5.399e-05, stop 4.3192e-05, target 7.5586e-05, opened 2026-12-07 23:16 UTC
- control: ZAP long at 8.915e-05, stop 7.132e-05, target 0.00012481, opened 2026-12-07 23:59 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order SANTAHAT REJECTED by guardrails: desk already has the maximum open positions

