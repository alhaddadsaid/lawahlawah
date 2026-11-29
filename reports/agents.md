# Agent desk (paper trading)

Updated 2026-11-29 14:18 UTC. Runs so far: 147. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4021 | 31 | -99379.23 | -138072.02 |
| control | macro | 83 | 47 | 20.48 | -388.09 |
| control | all | 4104 | 31 | -99358.75 | -138460.11 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Split long at 5.723e-05, stop 4.5784e-05, target 8.0122e-05, opened 2026-11-29 12:19 UTC
- control: STEADY long at 0.0004789, stop 0.00038312, target 0.00067046, opened 2026-11-29 12:28 UTC
- control: nelson long at 0.0001043, stop 8.344e-05, target 0.00014602, opened 2026-11-29 13:47 UTC
- control: Artcoin long at 0.0001654, stop 0.00013232, target 0.00023156, opened 2026-11-29 13:56 UTC
- control: CEO long at 0.0004671, stop 0.00037368, target 0.00065394, opened 2026-11-29 14:11 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- control: order STEADY REJECTED by guardrails: desk already has the maximum open positions

