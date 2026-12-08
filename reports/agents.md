# Agent desk (paper trading)

Updated 2026-12-08 11:27 UTC. Runs so far: 166. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4489 | 31 | -110151.73 | -153368.3 |
| control | macro | 90 | 46 | -501.21 | -938.22 |
| control | all | 4579 | 31 | -110652.94 | -154306.52 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD short at 3812.2, stop 3827.44, target 3789.35, opened 2026-12-08 07:33 UTC
- control: PsyopAnime long at 0.000589, stop 0.0004712, target 0.0008246, opened 2026-12-08 09:46 UTC
- control: BITCOINER long at 0.0001537, stop 0.00012296, target 0.00021518, opened 2026-12-08 10:11 UTC
- control: HOGE long at 0.0002901, stop 0.00023208, target 0.00040614, opened 2026-12-08 11:03 UTC
- control: Blip long at 0.0001715, stop 0.0001372, target 0.0002401, opened 2026-12-08 11:18 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order SANTAHAT REJECTED by guardrails: desk already has the maximum open positions

