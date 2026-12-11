# MES diagnostic forward review — December 11, 2026

Both named A/B Diagnostic Forward alerts visually confirmed green Active under iaqhan_sidegig on CME_MINI:MES1!, 15m. Expiration: A January 14, 2027 at 21:12; B January 14, 2027 at 21:11 (dialog timezone unlabeled). Order fills only, original messages, App/Toasts retained. No orders or alert/source/calendar changes made.

Eight new live fill events: four ENTRY_FILL, two STOP_EXIT, two RTH_CLOSE; zero TARGET_EXIT. Four SIGNAL events explicitly inferred from ENTRY_FILL metadata, not independently received. Two completed trades per candidate, December 8–9. No new events/trades observed December 7, 10 or 11. New entries match next-bar-open timestamps, one contract and one trade per candidate per session. Original forward start and November 13-to-reactivation gap preserved; exact reactivation time remains unknown.

December 8 both: net -$15.25, matching exports. December 9 stop-fill mismatches: A live 7235.25 versus export 7237.50, net -$267.75 versus -$256.50; B live 7233.00 versus export 7237.50, net -$285.25 versus -$262.75. Live fills retained. Matching-entry export commission is $1.50 round trip. Export excursions for mismatched rows remain blank in the forward CSVs; raw export evidence retained. No historical backfill or overwriting prior live fills.

B December 9 signal at 10:00 ET: ADX14 20.0674826; margin +0.0674826; +DI14 21.20818254; -DI14 21.14262006; spread +0.06556248. First near-threshold/feed-sensitive signal; included under frozen rule, not filtered. B entry 10:15 ET versus A 10:00 ET.

| Cumulative metric | A | B |
|---|---:|---:|
| Signals | 23 | 19 |
| Completed trades | 23 | 19 |
| Week net P&L USD | -283.00 | -300.50 |
| Win rate | 47.83% | 31.58% |
| Dollar profit factor after commissions | 0.8466 | 0.5132 |
| Expectancy R | -0.0062 | -0.1432 |
| Net P&L USD | -222.00 | -692.25 |
| Closed-equity max drawdown USD | 734.75 | 1028.50 |
| Near-threshold signals | 0 | 1 |

R uses net P&L / initial stop risk USD. Drawdown is closed-equity only. Raw matching export excursion USD preserved; point/R conversions and actual slippage unavailable and blank. Exit times are alert trigger times, not independently verified intrabar execution timestamps. Actual Paper Trading account fills kept separate. Exact malformed symbol serialization normalized only for parsing; raw messages retained. TradingView UI now offers trade CSV under Manage strategy > Download > Download list of trades.

**Before year-end:** the 2026-only calendar prevents 2027 entries. Reviewed 2027 holiday-calendar maintenance and refreshed alert snapshots remain needed. Alert expiration January 14 is 34 days away. This review does not modify the calendar or snapshots.
