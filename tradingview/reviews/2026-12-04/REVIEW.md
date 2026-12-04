# MES forward review — December 4, 2026

Both alerts visually verified green Active under iaqhan_sidegig on CME_MINI:MES1!, 15m. Order fills only and original messages preserved. A expiry January 14, 2027 at 21:12; B at 21:11 (dialog timezone unlabeled). No alert, source, calendar, or account orders changed.

Collected 16 new live fill events November 30–December 3: eight ENTRY_FILL, two STOP_EXIT, six RTH_CLOSE, zero TARGET_EXIT. Eight SIGNAL records explicitly inferred from entry metadata, not standalone received alerts. No December 4 event or trade was present. Deduplicated by candidate/signal/event/time/price and appended four completed trades per candidate. All eight match export entry/exit prices and net P&L with $1.50 round-trip commission. Signal to next-bar-open metadata and one contract/one trade per session verified on these new trades. B ADX/DI and margins preserved; zero new near-threshold signals. December 3 B entered 30 minutes later than A; B lost $21.50 versus A gaining $56.00.

| Metric | A | B |
|---|---:|---:|
| Signals / completed trades | 21 / 21 | 17 / 17 |
| New completed trades | 4 | 4 |
| Week net P&L | -$306.00 | -$383.50 |
| Cumulative win rate | 52.38% | 35.29% |
| Dollar profit factor after commissions | 1.0524 | 0.6507 |
| Expectancy R | 0.0490 | -0.0887 |
| Cumulative net P&L | $61.00 | -$391.75 |
| Closed-equity max drawdown | $507.75 | $728.00 |
| Near-threshold signals | 0 | 0 |

Live alert fills define the prospective record. Prior historical-export fill mismatches remain unchanged. Export excursion USD retained for matching new trades; MFE/MAE points/R and actual slippage remain blank because their conventions or actual account fills are unavailable. R uses net P&L divided by initial stop risk in dollars. Drawdown is closed-equity only. Exit timestamps are live alert trigger timestamps; exact intrabar execution timestamps are not independently verified. RTH exports label the 15:45 bar; alerts trigger at 16:00 ET (November 30 at 16:00:01). Raw malformed symbol JSON preserved; only exact symbol serialization normalized for parsing. Historical export trade IDs roll with the available chart history.

Original start remains 2026-10-13T04:10:53.537Z. November 13-to-reactivation gap remains; user-reported November 16 renewal is not an exact reactivation timestamp. No backfill or clock reset. Actual Paper Trading account fills remain separate.

**Before January:** the 2026-only calendar prevents 2027 entries despite Active alerts. Reviewed 2027 holiday-calendar maintenance and refreshed alert snapshots are required before year-end. Expiry is January 14, 2027, 41 days after this review. No calendar or snapshot changes made.
