# Agent desk (paper trading)

Updated 2026-12-24 02:43 UTC. Runs so far: 208. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 5469 | 31 | -133906.73 | -186565.52 |
| control | macro | 128 | 47 | -772.29 | -1391.76 |
| control | all | 5597 | 31 | -134679.02 | -187957.28 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: KINS long at 0.0003974, stop 0.00031792, target 0.00055636, opened 2026-12-24 01:05 UTC
- control: Grinch long at 0.0001473, stop 0.00011784, target 0.00020622, opened 2026-12-24 01:08 UTC
- control: Monkey long at 0.0001226, stop 9.808e-05, target 0.00017164, opened 2026-12-24 01:14 UTC
- control: DOUGH long at 8.241e-05, stop 6.5928e-05, target 0.000115374, opened 2026-12-24 02:09 UTC
- control: CLANKER long at 9.411e-05, stop 7.5288e-05, target 0.000131754, opened 2026-12-24 02:43 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-24 02:43 UTC control: OPENED CLANKER long at 9.411e-05 (stop 7.5288e-05, target 0.000131754) - control: frozen v3 rules

