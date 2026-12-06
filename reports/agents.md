# Agent desk (paper trading)

Updated 2026-12-06 11:19 UTC. Runs so far: 161. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4356 | 31 | -107366.47 | -149290.36 |
| control | macro | 88 | 45 | -541.65 | -971.32 |
| control | all | 4444 | 31 | -107908.12 | -150261.68 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Blep long at 0.0001274, stop 0.00010192, target 0.00017836, opened 2026-12-06 09:30 UTC
- control: JIMMY long at 0.0001755, stop 0.0001404, target 0.0002457, opened 2026-12-06 10:43 UTC
- control: クマ long at 9.9e-05, stop 7.92e-05, target 0.0001386, opened 2026-12-06 11:13 UTC
- control: Pinu long at 7.478e-05, stop 5.9824e-05, target 0.000104692, opened 2026-12-06 11:19 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-06 11:19 UTC control: OPENED Pinu long at 7.478e-05 (stop 5.9824e-05, target 0.000104692) - control: frozen v3 rules

