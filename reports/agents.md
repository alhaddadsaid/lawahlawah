# Agent desk (paper trading)

Updated 2026-12-16 06:14 UTC. Runs so far: 178. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4791 | 31 | -116794.88 | -162938.55 |
| control | macro | 105 | 47 | -245.43 | -747.04 |
| control | all | 4896 | 32 | -117040.31 | -163685.59 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GBPUSD long at 1.28231, stop 1.28135, target 1.28376, opened 2026-12-16 04:00 UTC
- control: Chud long at 0.0004521, stop 0.00036168, target 0.00063294, opened 2026-12-16 05:37 UTC
- control: Achi long at 0.0001024, stop 8.192e-05, target 0.00014336, opened 2026-12-16 06:05 UTC
- control: HAMX long at 5.619e-05, stop 4.4952e-05, target 7.8666e-05, opened 2026-12-16 06:11 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: CLOSED Popcat (stop) P&L $-92.7 normal, $-100.58 pessimistic

