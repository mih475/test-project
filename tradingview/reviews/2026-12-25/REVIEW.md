# MES diagnostic forward review — December 25, 2026

Both alerts visually confirmed green Active in account iaqhan_sidegig on CME_MINI:MES1!, 15m. Order fills only. Expiration read directly: A January 14, 2027 at 21:12; B January 14, 2027 at 21:11. Expiry timezone is unlabeled. No alert settings, scripts, calendar, or account orders changed.

Four new fill events on December 23: one ENTRY_FILL and TARGET_EXIT per candidate. Two SIGNAL records inferred from entry metadata, not received standalone alerts. Log reaches before the prior saved cutoff; no other new events observed. No new stop or RTH-close events. Deduplicated by candidate, signal timestamp, event, alert time and fill price; existing trade rows preserved.

A: signal 12:30 ET, entry 12:45 at 7414.75; exit alert 15:37:56 at 7431.50; net +$82.25. B: signal 13:15 ET, entry 13:30 at 7423; exit alert 15:51:49 at 7438; net +$73.50. Both entry/exit prices, $1.50 round-trip commissions and net P&L match the downloaded strategy exports. Raw excursion dollars retained; point/R excursion conversions and actual slippage remain blank. Exit timestamps are alert trigger times. Actual TradingView Paper Trading account fills excluded.

B signal ADX14 20.8078918, margin +0.8078918, +DI14 28.93031734, -DI14 13.19813235, spread 15.73218499. Not near threshold. Prior near-threshold signal remains included.

| Cumulative metric | A | B |
|---|---:|---:|
| Signals / completed trades | 27 / 27 | 23 / 23 |
| Win rate | 55.56% | 39.13% |
| Dollar profit factor after commissions | 1.279 | 0.789 |
| Expectancy R | +0.103 | -0.050 |
| Net P&L | $403.25 | -$315.75 |
| Closed-equity maximum drawdown | $734.75 | $1,105.00 |
| Near-threshold signals | 0 | 1 |

R uses net P&L divided by initial stop risk. Drawdown is closed equity, not intratrade. Prior live/export discrepancies are retained; no historical rows were overwritten. Raw malformed-symbol messages are preserved with that field normalized only for parsing.

Original forward start 2026-10-13T04:10:53.537Z retained. November 13-to-reactivation gap retained; exact reactivation timestamp remains unknown. User-reported November 16 renewal does not establish its exact time. No backfill from historical exports.

**Action needed before January:** existing 2026-only Pine calendar prevents 2027 entries even while alerts remain Active. A reviewed 2027 holiday-calendar maintenance update and refreshed alert snapshots are required, preserving all frozen rules. This review did not perform those changes. January 14 expiry is 20 days away.
