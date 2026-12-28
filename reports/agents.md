# Agent desk (paper trading)

Updated 2026-12-28 11:00 UTC. Runs so far: 225. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5957 | 31 | -142108.49 | -199562.15 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 6087 | 31 | -142887.7 | -200973.47 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: SAKURA  long at 0.0001753, stop 0.00014024, target 0.00024542, opened 2026-12-28 09:14 UTC
- control: three long at 0.0006726, stop 0.00053808, target 0.00094164, opened 2026-12-28 09:32 UTC
- control: Pois long at 8.604e-05, stop 6.8832e-05, target 0.000120456, opened 2026-12-28 10:00 UTC
- control: LOOKSMAX long at 0.0002677, stop 0.00021416, target 0.00037478, opened 2026-12-28 10:15 UTC
- control: Hedwig long at 0.0001068, stop 8.544e-05, target 0.00014952, opened 2026-12-28 11:00 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-28 11:00 UTC control: OPENED Hedwig long at 0.0001068 (stop 8.544e-05, target 0.00014952) - control: frozen v3 rules
- control: order GBPUSD REJECTED by guardrails: desk already has the maximum open positions

