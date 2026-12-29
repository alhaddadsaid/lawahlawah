# Agent desk (paper trading)

Updated 2026-12-29 10:05 UTC. Runs so far: 228. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6036 | 31 | -143191.66 | -201427.81 |
| control | macro | 133 | 47 | -887.14 | -1540.3 |
| control | all | 6169 | 31 | -144078.8 | -202968.11 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Punch long at 0.0009501, stop 0.00076008, target 0.00133014, opened 2026-12-29 08:36 UTC
- control: WUF long at 6.07e-05, stop 4.856e-05, target 8.498e-05, opened 2026-12-29 09:43 UTC
- control: MOLLOP long at 5.664e-05, stop 4.5312e-05, target 7.9296e-05, opened 2026-12-29 09:46 UTC
- control: CLANK long at 9.589e-05, stop 7.6712e-05, target 0.000134246, opened 2026-12-29 10:01 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: CLOSED $1 (time) P&L $-25.39 normal, $-35.0 pessimistic

