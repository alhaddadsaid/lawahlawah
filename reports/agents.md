# Agent desk (paper trading)

Updated 2026-12-13 20:33 UTC. Runs so far: 175. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4723 | 31 | -114427.7 | -159934.66 |
| control | macro | 100 | 47 | -201.86 | -676.37 |
| control | all | 4823 | 32 | -114629.56 | -160611.03 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: ADAM long at 0.0002234, stop 0.00017872, target 0.00031276, opened 2026-12-13 20:09 UTC
- control: CONCENTRIC long at 8.462e-05, stop 6.7696e-05, target 0.000118468, opened 2026-12-13 20:15 UTC
- control: xQc long at 0.0001156, stop 9.248e-05, target 0.00016184, opened 2026-12-13 20:20 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: CLOSED cutecat (stop) P&L $-199.29 normal, $-204.44 pessimistic

