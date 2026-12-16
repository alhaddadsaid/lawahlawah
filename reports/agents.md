# Agent desk (paper trading)

Updated 2026-12-16 23:49 UTC. Runs so far: 180. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4825 | 31 | -117638.4 | -164109.15 |
| control | macro | 108 | 46 | -1011.5 | -1529.61 |
| control | all | 4933 | 32 | -118649.9 | -165638.76 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD short at 1.06712, stop 1.06819, target 1.06552, opened 2026-12-16 21:38 UTC
- control: BROK long at 0.000225, stop 0.00018, target 0.000315, opened 2026-12-16 22:33 UTC
- control: BEANIE long at 6.888e-05, stop 5.5104e-05, target 9.6432e-05, opened 2026-12-16 23:34 UTC
- control: Punch long at 0.0009789, stop 0.00078312, target 0.00137046, opened 2026-12-16 23:43 UTC
- control: SHIBU long at 8.622e-05, stop 6.8976e-05, target 0.000120708, opened 2026-12-16 23:49 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-16 23:49 UTC control: OPENED SHIBU long at 8.622e-05 (stop 6.8976e-05, target 0.000120708) - control: frozen v3 rules

