# Agent desk (paper trading)

Updated 2026-12-25 12:11 UTC. Runs so far: 213. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5610 | 31 | -136572.04 | -190608.61 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 5740 | 31 | -137351.25 | -192019.93 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: KEKIUS long at 0.000114, stop 9.12e-05, target 0.0001596, opened 2026-12-25 10:28 UTC
- control: Ladder long at 0.0001082, stop 8.656e-05, target 0.00015148, opened 2026-12-25 11:04 UTC
- control: KEKMAS long at 0.0001696, stop 0.00013568, target 0.00023744, opened 2026-12-25 11:19 UTC
- control: ULTRON long at 9.178e-05, stop 7.3424e-05, target 0.000128492, opened 2026-12-25 12:02 UTC
- control: Grinch long at 0.0001387, stop 0.00011096, target 0.00019418, opened 2026-12-25 12:11 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-25 12:11 UTC control: OPENED Grinch long at 0.0001387 (stop 0.00011096, target 0.00019418) - control: frozen v3 rules

