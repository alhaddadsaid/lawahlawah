# Agent desk (paper trading)

Updated 2026-12-13 18:18 UTC. Runs so far: 175. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4713 | 31 | -114591.86 | -159992.05 |
| control | macro | 100 | 47 | -201.86 | -676.37 |
| control | all | 4813 | 32 | -114793.72 | -160668.42 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: BRUME long at 5.557e-05, stop 4.4456e-05, target 7.7798e-05, opened 2026-12-13 17:58 UTC
- control: EPEP long at 5.773e-05, stop 4.6184e-05, target 8.0822e-05, opened 2026-12-13 18:04 UTC
- control: CONCENTRIC long at 4.719e-05, stop 3.7752e-05, target 6.6066e-05, opened 2026-12-13 18:13 UTC
- control: ZK256 long at 5.417e-05, stop 4.3336e-05, target 7.5838e-05, opened 2026-12-13 18:16 UTC
- control: WOMAN long at 5.516e-05, stop 4.4128e-05, target 7.7224e-05, opened 2026-12-13 18:18 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-13 18:18 UTC control: OPENED WOMAN long at 5.516e-05 (stop 4.4128e-05, target 7.7224e-05) - control: frozen v3 rules

