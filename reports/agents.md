# Agent desk (paper trading)

Updated 2027-01-01 10:13 UTC. Runs so far: 238. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6312 | 31 | -149541.5 | -210445.62 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6450 | 31 | -151005.84 | -212588.35 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: faucet long at 0.0001414, stop 0.00011312, target 0.00019796, opened 2027-01-01 08:42 UTC
- control: MARGARET long at 0.0001086, stop 8.688e-05, target 0.00015204, opened 2027-01-01 09:34 UTC
- control: GABL long at 5.055e-05, stop 4.044e-05, target 7.077e-05, opened 2027-01-01 09:37 UTC
- control: SF long at 0.0001224, stop 9.792e-05, target 0.00017136, opened 2027-01-01 10:10 UTC
- control: AGENT4 long at 0.0001026, stop 8.208e-05, target 0.00014364, opened 2027-01-01 10:13 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2027-01-01 10:13 UTC control: OPENED AGENT4 long at 0.0001026 (stop 8.208e-05, target 0.00014364) - control: frozen v3 rules

