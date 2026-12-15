# Agent desk (paper trading)

Updated 2026-12-15 10:28 UTC. Runs so far: 177. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4771 | 31 | -115767.27 | -161732.17 |
| control | macro | 103 | 48 | -28.03 | -520.15 |
| control | all | 4874 | 32 | -115795.3 | -162252.32 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD long at 3721.2, stop 3707.48, target 3741.78, opened 2026-12-15 06:02 UTC
- control: BAGSPAY long at 0.0003914, stop 0.00031312, target 0.00054796, opened 2026-12-15 09:05 UTC
- control: GBPUSD long at 1.28424, stop 1.28321, target 1.28578, opened 2026-12-15 10:00 UTC
- control: Bluvvy long at 8.255e-05, stop 6.604e-05, target 0.00011557, opened 2026-12-15 10:18 UTC
- control: Poppy long at 0.0001499, stop 0.00011992, target 0.00020986, opened 2026-12-15 10:28 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-15 10:28 UTC control: OPENED Poppy long at 0.0001499 (stop 0.00011992, target 0.00020986) - control: frozen v3 rules

