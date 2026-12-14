# Agent desk (paper trading)

Updated 2026-12-14 10:00 UTC. Runs so far: 176. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4737 | 31 | -115042.57 | -160677.33 |
| control | macro | 101 | 48 | -62.13 | -543.98 |
| control | all | 4838 | 32 | -115104.7 | -161221.31 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD long at 3714.4, stop 3699.96, target 3736.06, opened 2026-12-14 09:02 UTC
- control: PAID long at 0.0008307, stop 0.00066456, target 0.00116298, opened 2026-12-14 09:33 UTC
- control: snowball long at 6.372e-05, stop 5.0976e-05, target 8.9208e-05, opened 2026-12-14 09:42 UTC
- control: Rizzmas long at 1.155e-06, stop 9.24e-07, target 1.617e-06, opened 2026-12-14 09:54 UTC
- control: Vibed long at 9.648e-05, stop 7.7184e-05, target 0.000135072, opened 2026-12-14 10:00 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- 2026-12-14 10:00 UTC control: OPENED Vibed long at 9.648e-05 (stop 7.7184e-05, target 0.000135072) - control: frozen v3 rules
- control: order EURUSD REJECTED by guardrails: desk already has the maximum open positions

