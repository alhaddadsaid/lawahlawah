# Agent desk (paper trading)

Updated 2026-11-29 12:10 UTC. Runs so far: 147. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4016 | 31 | -99471.29 | -138110.43 |
| control | macro | 83 | 47 | 20.48 | -388.09 |
| control | all | 4099 | 31 | -99450.81 | -138498.52 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: nelson long at 8.124e-05, stop 6.4992e-05, target 0.000113736, opened 2026-11-29 11:30 UTC
- control: Artcoin long at 0.0001482, stop 0.00011856, target 0.00020748, opened 2026-11-29 11:49 UTC
- control: STEADY long at 0.0004279, stop 0.00034232, target 0.00059906, opened 2026-11-29 11:58 UTC
- control: CHUD long at 0.0001011, stop 8.088e-05, target 0.00014154, opened 2026-11-29 12:00 UTC
- control: CEO long at 0.0004107, stop 0.00032856, target 0.00057498, opened 2026-11-29 12:04 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order Artcoin REJECTED by guardrails: desk already has the maximum open positions

