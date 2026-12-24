# Agent desk (paper trading)

Updated 2026-12-24 14:24 UTC. Runs so far: 209. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5515 | 31 | -134465.96 | -187582.21 |
| control | macro | 128 | 47 | -772.29 | -1391.76 |
| control | all | 5643 | 31 | -135238.25 | -188973.97 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Grinch long at 0.0001722, stop 0.00013776, target 0.00024108, opened 2026-12-24 14:03 UTC
- control: ZECT long at 0.0001005, stop 8.04e-05, target 0.0001407, opened 2026-12-24 14:06 UTC
- control: PAIR long at 5.776e-05, stop 4.6208e-05, target 8.0864e-05, opened 2026-12-24 14:15 UTC
- control: KM long at 0.0001474, stop 0.00011792, target 0.00020636, opened 2026-12-24 14:18 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order ZECT REJECTED by guardrails: ZECT already open

