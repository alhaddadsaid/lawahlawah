# Agent desk (paper trading)

Updated 2026-11-29 17:58 UTC. Runs so far: 148. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4026 | 31 | -99441.87 | -138184.34 |
| control | macro | 83 | 47 | 20.48 | -388.09 |
| control | all | 4109 | 31 | -99421.39 | -138572.43 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: SLOPCORE long at 0.0002048, stop 0.00016384, target 0.00028672, opened 2026-11-29 17:40 UTC
- control: CEO long at 0.0005249, stop 0.00041992, target 0.00073486, opened 2026-11-29 17:46 UTC
- control: Bully long at 0.0001293, stop 0.00010344, target 0.00018102, opened 2026-11-29 17:49 UTC
- control: STEADY long at 0.0005276, stop 0.00042208, target 0.00073864, opened 2026-11-29 17:52 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order SLOPCORE REJECTED by guardrails: SLOPCORE already open

