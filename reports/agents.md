# Agent desk (paper trading)

Updated 2026-12-09 09:01 UTC. Runs so far: 168. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4542 | 31 | -111470.1 | -155196.49 |
| control | macro | 92 | 47 | -216.54 | -664.06 |
| control | all | 4634 | 31 | -111686.64 | -155860.55 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: EURUSD short at 1.08684, stop 1.0879, target 1.08525, opened 2026-12-08 20:15 UTC
- control: ®️ long at 0.0001008, stop 8.064e-05, target 0.00014112, opened 2026-12-09 08:38 UTC
- control: RUMORS long at 6.537e-05, stop 5.2296e-05, target 9.1518e-05, opened 2026-12-09 08:49 UTC
- control: LDR long at 0.0001039, stop 8.312e-05, target 0.00014546, opened 2026-12-09 08:58 UTC
- control: W&K long at 5.498e-05, stop 4.3984e-05, target 7.6972e-05, opened 2026-12-09 09:01 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-09 09:01 UTC control: OPENED W&K long at 5.498e-05 (stop 4.3984e-05, target 7.6972e-05) - control: frozen v3 rules

