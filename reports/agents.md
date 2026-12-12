# Agent desk (paper trading)

Updated 2026-12-12 14:09 UTC. Runs so far: 173. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4661 | 31 | -112932.62 | -157842.03 |
| control | macro | 99 | 46 | -241.16 | -711.83 |
| control | all | 4760 | 32 | -113173.78 | -158553.86 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD long at 1.07852, stop 1.07721, target 1.08047, opened 2026-12-11 21:00 UTC
- control: CLAVICULAR long at 8.261e-05, stop 6.6088e-05, target 0.000115654, opened 2026-12-12 12:13 UTC
- control: MERKLE long at 8.505e-05, stop 6.804e-05, target 0.00011907, opened 2026-12-12 13:29 UTC
- control: Rizzmas long at 7.024e-07, stop 5.6192e-07, target 9.8336e-07, opened 2026-12-12 13:48 UTC
- control: BROK long at 8.409e-05, stop 6.7272e-05, target 0.000117726, opened 2026-12-12 14:09 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-12 14:09 UTC control: OPENED BROK long at 8.409e-05 (stop 6.7272e-05, target 0.000117726) - control: frozen v3 rules

