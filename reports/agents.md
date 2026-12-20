# Agent desk (paper trading)

Updated 2026-12-20 18:42 UTC. Runs so far: 195. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5156 | 31 | -125867.41 | -175522.03 |
| control | macro | 114 | 46 | -917.45 | -1459.31 |
| control | all | 5270 | 31 | -126784.86 | -176981.34 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: three long at 0.000681, stop 0.0005448, target 0.0009534, opened 2026-12-20 17:17 UTC
- control: Punch long at 0.0009349, stop 0.00074792, target 0.00130886, opened 2026-12-20 17:35 UTC
- control: RATTLE long at 8.541e-05, stop 6.8328e-05, target 0.000119574, opened 2026-12-20 17:41 UTC
- control: RUNES long at 9.759e-05, stop 7.8072e-05, target 0.000136626, opened 2026-12-20 18:26 UTC
- control: BLOCKFLY long at 8.318e-05, stop 6.6544e-05, target 0.000116452, opened 2026-12-20 18:42 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-20 18:42 UTC control: OPENED BLOCKFLY long at 8.318e-05 (stop 6.6544e-05, target 0.000116452) - control: frozen v3 rules

