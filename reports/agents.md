# Agent desk (paper trading)

Updated 2026-12-06 21:58 UTC. Runs so far: 162. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4383 | 31 | -107866.28 | -150054.26 |
| control | macro | 88 | 45 | -541.65 | -971.32 |
| control | all | 4471 | 31 | -108407.93 | -151025.58 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: HKR long at 0.0001124, stop 8.992e-05, target 0.00015736, opened 2026-12-06 20:24 UTC
- control: LAURA long at 8.674e-05, stop 6.9392e-05, target 0.000121436, opened 2026-12-06 21:43 UTC
- control: TEST long at 0.0001175, stop 9.4e-05, target 0.0001645, opened 2026-12-06 21:46 UTC
- control: s/acc long at 7.168e-05, stop 5.7344e-05, target 0.000100352, opened 2026-12-06 21:58 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-06 21:58 UTC control: OPENED s/acc long at 7.168e-05 (stop 5.7344e-05, target 0.000100352) - control: frozen v3 rules

