# Agent desk (paper trading)

Updated 2026-12-30 21:05 UTC. Runs so far: 233. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 6161 | 31 | -145901.8 | -205350.5 |
| control | macro | 136 | 46 | -1224.65 | -1892.72 |
| control | all | 6297 | 31 | -147126.45 | -207243.22 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: $1 long at 0.001062, stop 0.0008496, target 0.0014868, opened 2026-12-30 19:14 UTC
- control: 2028 long at 0.0001306, stop 0.00010448, target 0.00018284, opened 2026-12-30 20:52 UTC
- control: GBPUSD long at 1.26995, stop 1.26861, target 1.27197, opened 2026-12-30 21:01 UTC
- control: LOOKSMAX long at 0.0001966, stop 0.00015728, target 0.00027524, opened 2026-12-30 21:04 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: CLOSED 2027 (time) P&L $-3.78 normal, $-13.93 pessimistic

