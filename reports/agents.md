# Agent desk (paper trading)

Updated 2026-12-31 23:42 UTC. Runs so far: 237. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6264 | 31 | -148429.11 | -208869.4 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6402 | 31 | -149893.45 | -211012.13 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Cheese long at 8.339e-05, stop 6.6712e-05, target 0.000116746, opened 2026-12-31 22:43 UTC
- control: $1 long at 0.001046, stop 0.0008368, target 0.0014644, opened 2026-12-31 23:04 UTC
- control: Optimi long at 7.297e-05, stop 5.8376e-05, target 0.000102158, opened 2026-12-31 23:17 UTC
- control: 20267 long at 0.0001421, stop 0.00011368, target 0.00019894, opened 2026-12-31 23:39 UTC
- control: 2027 long at 9.15e-05, stop 7.32e-05, target 0.0001281, opened 2026-12-31 23:42 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-31 23:42 UTC control: OPENED 2027 long at 9.15e-05 (stop 7.32e-05, target 0.0001281) - control: frozen v3 rules

