# Agent desk (paper trading)

Updated 2026-12-07 09:37 UTC. Runs so far: 164. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4426 | 31 | -108734.04 | -151340.78 |
| control | macro | 88 | 45 | -541.65 | -971.32 |
| control | all | 4514 | 31 | -109275.69 | -152312.1 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: Jesus long at 0.0001156, stop 9.248e-05, target 0.00016184, opened 2026-12-07 07:57 UTC
- control: BITCOINER long at 0.0002115, stop 0.0001692, target 0.0002961, opened 2026-12-07 08:33 UTC
- control: drooling long at 9.65e-05, stop 7.72e-05, target 0.0001351, opened 2026-12-07 08:40 UTC
- control: GOLD long at 3820.7, stop 3797.13, target 3856.06, opened 2026-12-07 09:01 UTC
- control: HKR long at 0.0001223, stop 9.784e-05, target 0.00017122, opened 2026-12-07 09:22 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order TERELAC REJECTED by guardrails: desk already has the maximum open positions

