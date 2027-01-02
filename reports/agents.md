# Agent desk (paper trading)

Updated 2027-01-02 13:03 UTC. Runs so far: 242. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6456 | 31 | -152971.52 | -215264.59 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6594 | 31 | -154435.86 | -217407.32 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Opium long at 0.0001109, stop 8.872e-05, target 0.00015526, opened 2027-01-02 11:41 UTC
- control: AF long at 5.732e-05, stop 4.5856e-05, target 8.0248e-05, opened 2027-01-02 12:39 UTC
- control: LM long at 9.21e-05, stop 7.368e-05, target 0.00012894, opened 2027-01-02 12:48 UTC
- control: mumunch long at 7.601e-05, stop 6.0808e-05, target 0.000106414, opened 2027-01-02 13:03 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2027-01-02 13:03 UTC control: OPENED mumunch long at 7.601e-05 (stop 6.0808e-05, target 0.000106414) - control: frozen v3 rules

