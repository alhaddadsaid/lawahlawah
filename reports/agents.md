# Agent desk (paper trading)

Updated 2027-01-01 09:00 UTC. Runs so far: 238. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6307 | 31 | -149664.93 | -210514.59 |
| control | macro | 138 | 45 | -1464.34 | -2142.73 |
| control | all | 6445 | 31 | -151129.27 | -212657.32 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: $1 long at 0.0009982, stop 0.00079856, target 0.00139748, opened 2027-01-01 07:57 UTC
- control: AGENT4 long at 5.264e-05, stop 4.2112e-05, target 7.3696e-05, opened 2027-01-01 08:09 UTC
- control: DEX long at 6.039e-05, stop 4.8312e-05, target 8.4546e-05, opened 2027-01-01 08:30 UTC
- control: faucet long at 0.0001414, stop 0.00011312, target 0.00019796, opened 2027-01-01 08:42 UTC
- control: MARGARET long at 6.347e-05, stop 5.0776e-05, target 8.8858e-05, opened 2027-01-01 09:00 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2027-01-01 09:00 UTC control: OPENED MARGARET long at 6.347e-05 (stop 5.0776e-05, target 8.8858e-05) - control: frozen v3 rules

