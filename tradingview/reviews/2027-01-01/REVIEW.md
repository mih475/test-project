# MES diagnostic forward review — January 1, 2027

Both alerts visually confirmed green Active under iaqhan_sidegig on CME_MINI:MES1!, 15m, at 2027-01-01T22:50:08Z. Order fills only. Expiration directly read: A January 14, 2027 at 21:12; B January 14, 2027 at 21:11 (UI timezone unlabeled). No source, calendar, alert snapshot, settings, or account orders changed.

Four new live events on December 28: A ENTRY_FILL and RTH_CLOSE, B ENTRY_FILL and TARGET_EXIT. Two SIGNAL records inferred from entry metadata, not separately received alerts. No new stop events. Visible log included the prior cutoff and earlier fills; no further new events observed through this review. December 31 is the last chart session. Original forward start 2026-10-13T04:10:53.537Z and November 13-to-reactivation gap retained. Exact reactivation timestamp remains unknown; no backfill.

A signal 10:00 ET, entry 10:15 at 7468.50, RTH close 16:00 at 7481.50, net +$63.50. Export exit bar is labeled 15:45; live alert confirms 16:00. B signal 12:15 ET, entry 12:30 at 7467.50, target exit alert 14:32:04 at 7482.75, net +$74.75. Both entry/exit prices, $1.50 round-trip commissions, and net P&L match downloaded strategy exports. Exit timestamps are live alert trigger times. Raw export excursion dollars preserved; point/R excursion conversions and actual slippage remain unavailable and blank. Paper Trading account fills excluded.

B signal ADX14 24.99463036, adx_margin_20 4.99463036, plus_di14 23.02691351, minus_di14 23.02233054, di_spread 0.00458297. Eligible under the frozen rule; no added DI margin filter. No new near-threshold ADX tag. Prior tagged signal remains included.

| Cumulative metric | A | B |
|---|---:|---:|
| Signals / completed trades | 28 / 28 | 24 / 24 |
| Win rate | 57.14% | 41.67% |
| Dollar profit factor after commissions | 1.323 | 0.839 |
| Expectancy R | +0.116 | -0.025 |
| Net P&L | $466.75 | -$241.00 |
| Closed-equity maximum drawdown | $734.75 | $1,105.00 |
| Near-threshold signals | 0 | 1 |

R uses net P&L divided by initial stop risk. Drawdown is closed-equity, not intratrade. Prior rows and known live/export discrepancies preserved. Exact raw malformed-symbol messages preserved; symbol normalized only for parsing. Event deduplication uses candidate, signal timestamp, event, alert time, and fill price; trade uniqueness checked by signal time separately per candidate.

**Calendar maintenance is overdue:** the existing 2026-only Pine calendar prevents 2027 entries even though both alerts show Active. Reviewed 2027 holiday-calendar maintenance and refreshed alert snapshots are needed before forward entries can resume. Frozen rules must remain unchanged. This review did not alter the source or snapshots. January 14 expiration is 13 days away.
