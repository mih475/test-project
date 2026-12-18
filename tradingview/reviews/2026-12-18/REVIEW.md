# MES diagnostic forward review — December 18, 2026

Both A/B Diagnostic Forward alerts visually confirmed green Active under iaqhan_sidegig on CME_MINI:MES1!, 15m. Expiry: A January 14, 2027 at 21:12; B January 14, 2027 at 21:11 (UI timezone unlabeled). Order fills only and original messages retained. No source, calendar, snapshots, or account orders changed.

Twelve new fill events for December 16–18: six ENTRY_FILL, five TARGET_EXIT, one RTH_CLOSE, zero STOP_EXIT. Six SIGNAL events explicitly inferred from entry metadata; standalone SIGNAL alerts are suppressed by fills-only. Three completed trades per candidate; no December 14–15 events/trades observed. New fills, net P&L and $1.50 round-trip commissions reconcile with matching exports. Next-bar-open entry metadata, one contract, one trade per candidate/day verified. A December 18 entry alert arrived at 10:00:01 ET; bar_time and export identify the 10:00 entry bar. Exact tick execution timestamp is unavailable.

December 16 A +$163.50, B -$76.50 (B entered later). December 17 both +$252.25; December 18 both +$127.25. No new near-threshold B signals; prior December 9 tagged signal retained. All signal B ADX/DI and margins preserved. Prior historical-export stop-fill mismatches remain unchanged.

| Cumulative metric | A | B |
|---|---:|---:|
| Signals | 26 | 22 |
| Completed trades | 26 | 22 |
| Week net P&L USD | 543.00 | 303.00 |
| Win rate | 53.85% | 36.36% |
| Dollar profit factor after commissions | 1.2219 | 0.7402 |
| Expectancy R | 0.0936 | -0.0643 |
| Net P&L USD | 321.00 | -389.25 |
| Closed-equity max drawdown USD | 734.75 | 1105.00 |
| Near-threshold signals | 0 | 1 |

R uses net P&L / initial stop risk USD. Drawdown is closed-equity only. Raw matching export excursion USD preserved; MFE/MAE point/R conversions and actual slippage remain blank. Exit times are live alert trigger timestamps. Original malformed symbol JSON retained; exact serialization normalized only for parsing. No historical exports used to invent prospective events. Actual Paper Trading account fills kept separate.

Original forward start 2026-10-13T04:10:53.537Z and November 13-to-reactivation gap preserved. Exact reactivation remains unknown; user-reported November 16 renewal does not establish a timestamp.

**Before year-end:** 2026-only Pine calendar prevents 2027 entries even while alerts are Active. Reviewed 2027 holiday-calendar maintenance and refreshed alert snapshots are needed before January. Expiration January 14 is 27 days away. No calendar/snapshot maintenance silently performed.
