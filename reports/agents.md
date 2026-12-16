# Agent desk (paper trading)

Updated 2026-12-16 02:19 UTC. Runs so far: 178. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4777 | 31 | -116172.79 | -162188.82 |
| control | macro | 105 | 47 | -245.43 | -747.04 |
| control | all | 4882 | 32 | -116418.22 | -162935.86 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Looksmaxing long at 0.0001033, stop 8.264e-05, target 0.00014462, opened 2026-12-16 01:00 UTC
- control: Zach long at 0.0001524, stop 0.00012192, target 0.00021336, opened 2026-12-16 01:06 UTC
- control: HAMX long at 8.536e-05, stop 6.8288e-05, target 0.000119504, opened 2026-12-16 01:09 UTC
- control: Singularity long at 0.0001076, stop 8.608e-05, target 0.00015064, opened 2026-12-16 01:43 UTC
- control: Albert long at 0.0002592, stop 0.00020736, target 0.00036288, opened 2026-12-16 02:19 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-16 02:19 UTC control: OPENED Albert long at 0.0002592 (stop 0.00020736, target 0.00036288) - control: frozen v3 rules

