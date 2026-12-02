# Agent desk (paper trading)

Updated 2026-12-02 11:58 UTC. Runs so far: 153. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4169 | 31 | -102806.34 | -142929.23 |
| control | macro | 86 | 45 | -586.64 | -1011.7 |
| control | all | 4255 | 31 | -103392.98 | -143940.93 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD long at 3636.1, stop 3616.22, target 3665.92, opened 2026-12-01 16:00 UTC
- control: DIGS long at 0.0003231, stop 0.00025848, target 0.00045234, opened 2026-12-02 11:03 UTC
- control: INFINITE long at 0.0001496, stop 0.00011968, target 0.00020944, opened 2026-12-02 11:09 UTC
- control: CAN long at 8.874e-05, stop 7.0992e-05, target 0.000124236, opened 2026-12-02 11:36 UTC
- control: STEADY long at 7.479e-05, stop 5.9832e-05, target 0.000104706, opened 2026-12-02 11:58 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- team: model call failed:  HTTP 401: invalid x-api-key
- 2026-12-02 11:58 UTC control: OPENED STEADY long at 7.479e-05 (stop 5.9832e-05, target 0.000104706) - control: frozen v3 rules

