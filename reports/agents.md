# Agent desk (paper trading)

Updated 2026-12-02 10:05 UTC. Runs so far: 153. Model: claude-haiku-5-5.

Money is paper, $10,000 per desk. Memecoin costs 2.5% (normal) and 5% (pessimistic) per side. Team desk: experimental, no strategy rules, sizes up to 10% (gold/forex with 10x leverage). Control desk: frozen v3 memecoin rules ($200 per trade) and random gold/forex trades risking $100.

| desk | market | closed trades | win % | P&L normal $ | P&L pessimistic $ |
|---|---|---|---|---|---|
| team | meme | 15 | 60 | -344.86 | -383.02 |
| team | macro | 4 | 0 | -15.18 | -15.5 |
| team | all | 19 | 47 | -360.04 | -398.52 |
| control | meme | 4159 | 31 | -102612.68 | -142637.98 |
| control | macro | 86 | 45 | -586.64 | -1011.7 |
| control | all | 4245 | 31 | -103199.32 | -143649.68 |

Verdict: too early, 19 of 50 team trades needed before judging.

## Open positions

- control: GOLD long at 3636.1, stop 3616.22, target 3665.92, opened 2026-12-01 16:00 UTC
- control: DIGS long at 0.0003365, stop 0.0002692, target 0.0004711, opened 2026-12-02 08:52 UTC
- control: DELIA long at 0.0001333, stop 0.00010664, target 0.00018662, opened 2026-12-02 09:13 UTC
- control: OSHI long at 0.0001036, stop 8.288e-05, target 0.00014504, opened 2026-12-02 09:25 UTC
- control: BUFFET long at 9.793e-05, stop 7.8344e-05, target 0.000137102, opened 2026-12-02 09:59 UTC

## Team

API spend today: $0.00 (cap $3, aiming for about $1.50)
- Lead (team lead and analyst, mission all): Decide what the team trades. Weigh every idea against costs and the journal. Look for repeatable edges, not one-off bets.
- Scout (researcher, mission macro): Bring ideas from prices, news, the economic calendar and politics. State each idea as a testable hypothesis.
- Sniper (execution, mission macro): Turn approved ideas into exact orders: size, optional stop and target, holding time, and early exits.
- FX Scout (FX researcher, mission macro): Propose testable EUR/USD and GBP/USD hypotheses from the economic calendar and news. Each idea needs entry, stop, target, max holding time and expected net edge after 0.7-1.6 pips round trip. No memecoin ideas.
- Skeptic (backtest and cost auditor, mission all): Before any trade, check the hypothesis against the journal and costs. Reject any idea without a pre-registered entry, stop, target, max hold and expected net edge. Track hit rate and net P&L per hypothesis.

## Last run

- control: order DIGS REJECTED by guardrails: desk already has the maximum open positions

