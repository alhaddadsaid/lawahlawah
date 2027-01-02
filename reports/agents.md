# Agent desk (paper trading)

Updated 2027-01-02 06:11 UTC. Runs so far: 241. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6425 | 31 | -152767.02 | -214747.41 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6563 | 31 | -154231.36 | -216890.14 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Opium long at 7.468e-05, stop 5.9744e-05, target 0.000104552, opened 2027-01-02 04:25 UTC
- control: DIABLO long at 0.0002267, stop 0.00018136, target 0.00031738, opened 2027-01-02 04:34 UTC
- control: LM long at 0.0001106, stop 8.848e-05, target 0.00015484, opened 2027-01-02 04:52 UTC
- control: MARGARET long at 8.354e-05, stop 6.6832e-05, target 0.000116956, opened 2027-01-02 05:50 UTC
- control: GROKBOY long at 7.404e-05, stop 5.9232e-05, target 0.000103656, opened 2027-01-02 06:11 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2027-01-02 06:11 UTC control: OPENED GROKBOY long at 7.404e-05 (stop 5.9232e-05, target 0.000103656) - control: frozen v3 rules

