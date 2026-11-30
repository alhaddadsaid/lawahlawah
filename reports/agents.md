# Agent desk (paper trading)

Updated 2026-11-30 09:55 UTC. Runs so far: 150. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4076 | 31 | -100127.79 | -139365.49 |
| control | macro | 83 | 47 | 20.48 | -388.09 |
| control | all | 4159 | 31 | -100107.31 | -139753.58 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: DIGS long at 0.000277, stop 0.0002216, target 0.0003878, opened 2026-11-30 08:01 UTC
- control: paws long at 0.0002452, stop 0.00019616, target 0.00034328, opened 2026-11-30 08:37 UTC
- control: DUCK long at 0.0001474, stop 0.00011792, target 0.00020636, opened 2026-11-30 09:41 UTC
- control: ANTS long at 0.0001936, stop 0.00015488, target 0.00027104, opened 2026-11-30 09:50 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: CLOSED OTC (time) P&L $-1.69 normal, $-11.9 pessimistic

