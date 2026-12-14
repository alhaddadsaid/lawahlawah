# Agent desk (paper trading)

Updated 2026-12-14 07:40 UTC. Runs so far: 176. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4733 | 31 | -115095.4 | -160687.78 |
| control | macro | 100 | 47 | -201.86 | -676.37 |
| control | all | 4833 | 32 | -115297.26 | -161364.15 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Vibed long at 5.569e-05, stop 4.4552e-05, target 7.7966e-05, opened 2026-12-14 07:40 UTC
- control: EURUSD short at 1.07805, stop 1.07873, target 1.07703, opened 2026-12-14 07:40 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

## Run started 2026-12-14 07:40 UTC
- control: CLOSED ADAM (time, while away) P&L $5.74 normal, $-4.66 pessimistic
- control: CLOSED FIONA (stop, while away) P&L $-54.44 normal, $-63.3 pessimistic
- control: CLOSED BRUME (stop, while away) P&L $-67.45 normal, $-75.98 pessimistic
- control: CLOSED MARKET (stop, while away) P&L $-194.35 normal, $-199.62 pessimistic
- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-14 07:40 UTC control: OPENED Vibed long at 5.569e-05 (stop 4.4552e-05, target 7.7966e-05) - control: frozen v3 rules
- 2026-12-14 07:40 UTC control: OPENED EURUSD short at 1.07805 (stop 1.07873, target 1.07703) - control: random direction

