# Agent desk (paper trading)

Updated 2027-01-02 11:53 UTC. Runs so far: 242. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6448 | 31 | -153034.47 | -215243.89 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6586 | 31 | -154498.81 | -217386.62 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: LM long at 0.0001233, stop 9.864e-05, target 0.00017262, opened 2027-01-02 11:17 UTC
- control: Opium long at 0.0001109, stop 8.872e-05, target 0.00015526, opened 2027-01-02 11:41 UTC
- control: AF long at 5.924e-05, stop 4.7392e-05, target 8.2936e-05, opened 2027-01-02 11:47 UTC
- control: Greg long at 8.65e-05, stop 6.92e-05, target 0.0001211, opened 2027-01-02 11:53 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2027-01-02 11:53 UTC control: OPENED Greg long at 8.65e-05 (stop 6.92e-05, target 0.0001211) - control: frozen v3 rules

