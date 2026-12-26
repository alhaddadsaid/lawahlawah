# Agent desk (paper trading)

Updated 2026-12-26 18:29 UTC. Runs so far: 218. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5771 | 31 | -139634.83 | -195244.21 |
| control | macro | 130 | 47 | -779.21 | -1411.32 |
| control | all | 5901 | 31 | -140414.04 | -196655.53 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Buckazoids long at 0.0002017, stop 0.00016136, target 0.00028238, opened 2026-12-26 18:10 UTC
- control: didi long at 7.846e-05, stop 6.2768e-05, target 0.000109844, opened 2026-12-26 18:22 UTC
- control: Pyon long at 0.0001235, stop 9.88e-05, target 0.0001729, opened 2026-12-26 18:25 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: CLOSED FlyTrader (time) P&L $-12.04 normal, $-21.99 pessimistic

