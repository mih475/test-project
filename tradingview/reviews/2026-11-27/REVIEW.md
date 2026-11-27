# MES forward review — November 27, 2026

Both alerts were directly observed green Active under iaqhan_sidegig on CME_MINI:MES1!, 15m, at approximately 22:22 UTC. Expiration remains January 14, 2027: A 21:12, B 21:11 (dialog timezone unlabeled). Conditions remain corresponding frozen strategies, Order fills only, original message. Edit dialogs canceled; no snapshots changed.

Ten new live fills were captured: five ENTRY_FILL and five RTH_CLOSE; five SIGNAL records are explicitly inferred from captured entry metadata because fills-only suppresses standalone signal alerts. No new target/stop exits. A has three new trades (November 23, 24, 25), B two (November 23, 25). Every new entry matches the next 15m bar after its signal; each exit alert is 16:00 ET. All five entry/exit prices, net P&L and commissions match the corresponding downloaded strategy exports. Deduplicated by candidate and signal timestamp before appending. No November 26 or 27 events/trades were present, consistent with the frozen holiday/shortened-session exclusions.

| Metric | A | B |
|---|---:|---:|
| New completed trades | 3 | 2 |
| Week net USD | -145.75 | -101.75 |
| Cumulative signals/completed | 17/17 | 13/13 |
| Win rate | 58.82% | 46.15% |
| Dollar profit factor after commissions | 1.4577 | 0.9888 |
| Expectancy R | 0.1635 | 0.0417 |
| Net USD | 367.00 | -8.25 |
| Closed-equity maximum drawdown USD | 230.50 | 429.25 |
| Near-threshold signals | 0 | 0 |

B signal ADX was 46.35015664 on November 23 and 24.13860250 on November 25. ADX margins, both DIs and DI spread are preserved in its separate CSV. No near-threshold signals were excluded. B had no November 24 entry while A lost $44; no claim is made about the particular failed filter component without signal-candle evidence.

Raw malformed symbol messages are preserved in events_raw.json; only that exact symbol field is normalized for parsing. Matching export favorable/adverse excursion USD retained; point/R conversions and actual slippage remain blank, consistent with existing records. Prior live/export discrepancies are not overwritten. Net R uses net P&L divided by initial entry-to-OR-low dollar risk; dollar PF uses dollar P&L, not R.

Original forward start remains 2026-10-13T04:10:53.537Z. Exact renewal/reactivation timestamp remains unknown. November 13-to-reactivation gap retained; current Active status and subsequent fills do not establish uninterrupted coverage. No historical trades were backfilled.

Before January: the 2026-only Pine calendar prevents 2027 entries. Reviewed 2027 holiday maintenance and refreshed alert snapshots are required, preserving all frozen rules. No source/calendar/alert edits or real/Paper Trading account orders were made. Actual account fills remain separate.
