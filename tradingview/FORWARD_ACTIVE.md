# MES diagnostic forward test — renewed alerts verified Active

**Current status, verified January 1, 2027:** both alerts visually green Active under iaqhan_sidegig, MES1! 15m, Order fills only. Expiry A January 14, 2027 at 21:12; B at 21:11 (timezone unlabeled). Four new live fills and two inferred signals on December 28 reconcile to matching exports: A RTH close +$63.50, B target +$74.75. Cumulative net A +$466.75 / 28 completed trades; B -$241.00 / 24. B near-threshold count remains one, included. Original start and November 13-to-reactivation gap preserved; exact reactivation unknown. See reviews/2027-01-01/REVIEW.md.

**Calendar maintenance overdue:** the 2026-only Pine calendar prevents 2027 entries despite Active alerts. Reviewed 2027 holiday-calendar maintenance and refreshed alert snapshots are required. No source, calendar, or snapshots changed during this review.

## Original activation and operating rules

Forward clock: 2026-10-13T04:10:53.537Z. Both TradingView alerts were observed Active.

A private Pine version 6; B private Pine version 5. Separate alerts named MES ORB A/B — Diagnostic Forward — 15m. Conditions: Order fills only (updated and visually reverified October 13), same chart 15 minutes. App and toast notifications enabled; webhook and email disabled. Initial expiration is November 12, 2026, shown in TradingView's alert dialog; review/renew before expiry. Alert snapshots are frozen when created; script changes require explicit review and new alerts.

Source of truth is TradingView MES 15-minute candles and the installed Python-style RTH indicator calculations, as approved. Historical ES exports are reference only. B remains ADX14 >=20 and +DI14 > -DI14. The recorded B values are from the signal candle, including ADX margin, DI spread, and near-threshold/feed-sensitive tag when abs(ADX-20)<=0.10. Tagging never changes eligibility.

TradingView's server alert log is the automatic event record. The fills-only setting records entry, target, stop and RTH-close emulator fills with actual simulated fill price and captured signal metadata. Standalone alert() SIGNAL calls are suppressed by this setting; reconcile signals from entry metadata and chart diagnostics. No webhook collector is connected, so GitHub CSVs do not update on each realtime event. Reconcile the alert log and strategy-trade exports into the separate A/B emulator logs during reviews; preserve signal-time metadata and ignore all events before the forward clock. Paper account fills belong exclusively in forward_test_paper_account.csv. Never relabel historical or paper-account fills as prospective emulator fills.

Emulator zero modeled slippage does not imply executable market fills. Target prices can round to ticks. MFE/MAE and R come from matching post-start trade exports and captured initial stop risk; missing values remain blank. Full same-feed historical initialization and one-minute intrabar parity remain limitations accepted for diagnostic observation.

No real or paper-account orders were submitted. Rules and shortened-session exclusions remain frozen. Calendar reviewed for 2026 only; update before 2027. Do not optimize based on interim results.

Weekly reconciliation and performance review is scheduled for Friday afternoons, America/Chicago, starting October 16. The review retrieves available alert events/trade exports and updates the separate GitHub CSVs; access failures are reported. The alert log runs on TradingView servers; CSV synchronization happens during reviews, not continuously.

## October 13 direct verification

Account iaqhan_sidegig. Both existing alerts were found with green Active status; no duplicates were created. Trigger changed to Order fills only, corresponding strategy and 15m interval confirmed, original JSON message preserved, webhook unchecked on both. Creation details shown: A October 12 21:10:07; B October 12 21:10:32. Expiration shown: A November 12 21:08; B November 12 22:10. These are UI timestamps; no timezone is labeled in the alert details. Forward clock was not restarted. No account orders submitted.





