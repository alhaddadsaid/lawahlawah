# Agent desk (paper trading)

Updated 2026-12-16 16:12 UTC. Runs so far: 179. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4809 | 31 | -117410.56 | -163723.03 |
| control | macro | 108 | 46 | -1011.5 | -1529.61 |
| control | all | 4917 | 32 | -118422.06 | -165252.64 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: paws long at 0.0002198, stop 0.00017584, target 0.00030772, opened 2026-12-16 15:04 UTC
- control: Rizzmas long at 7.281e-07, stop 5.8248e-07, target 1.01934e-06, opened 2026-12-16 15:13 UTC
- control: Punch long at 0.0009566, stop 0.00076528, target 0.00133924, opened 2026-12-16 15:32 UTC
- control: TETSUO long at 0.0002003, stop 0.00016024, target 0.00028042, opened 2026-12-16 15:41 UTC
- control: ONPAPER long at 8.178e-05, stop 6.5424e-05, target 0.000114492, opened 2026-12-16 16:12 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-16 16:12 UTC control: OPENED ONPAPER long at 8.178e-05 (stop 6.5424e-05, target 0.000114492) - control: frozen v3 rules

