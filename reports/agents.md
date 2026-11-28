# Agent desk (paper trading)

Updated 2026-11-28 22:02 UTC. Runs so far: 145. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 3986 | 31 | -99587.63 | -137916.09 |
| control | macro | 83 | 47 | 20.48 | -388.09 |
| control | all | 4069 | 31 | -99567.15 | -138304.18 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: CEO long at 0.000159, stop 0.0001272, target 0.0002226, opened 2026-11-28 21:04 UTC
- control: STEADY long at 0.0001956, stop 0.00015648, target 0.00027384, opened 2026-11-28 21:22 UTC
- control: PAID long at 0.001155, stop 0.000924, target 0.001617, opened 2026-11-28 21:28 UTC
- control: Artcoin long at 0.0001408, stop 0.00011264, target 0.00019712, opened 2026-11-28 21:52 UTC
- control: JIFFPOM long at 0.0002231, stop 0.00017848, target 0.00031234, opened 2026-11-28 22:02 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-11-28 22:02 UTC control: OPENED JIFFPOM long at 0.0002231 (stop 0.00017848, target 0.00031234) - control: frozen v3 rules

