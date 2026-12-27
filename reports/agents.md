# Agent desk (paper trading)

Updated 2026-12-27 12:36 UTC. Runs so far: 221. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5842 | 31 | -139897.78 | -196228.6 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 5972 | 31 | -140676.99 | -197639.92 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: $1 long at 0.00157, stop 0.001256, target 0.002198, opened 2026-12-27 10:46 UTC
- control: JOB long at 0.0001986, stop 0.00015888, target 0.00027804, opened 2026-12-27 10:49 UTC
- control: OTC long at 0.0008761, stop 0.00070088, target 0.00122654, opened 2026-12-27 11:08 UTC
- control: DEXDATA long at 0.0001159, stop 9.272e-05, target 0.00016226, opened 2026-12-27 12:05 UTC
- control: BridgePad long at 6.128e-05, stop 4.9024e-05, target 8.5792e-05, opened 2026-12-27 12:11 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order JOB REJECTED by guardrails: desk already has the maximum open positions

