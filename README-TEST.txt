GITA GLOBAL V7.0 - TEST candidate
================================
Based on V6.7.5 TEST, using the existing TEST Supabase project.
No production database was contacted or changed. Do not use this build for actual sales.

Deploy index.html, sw.js, manifest.json, icon.png to the existing TEST website only.
Export a backup of the TEST data first, refresh the service worker, sign in using the TEST owner account.
Use synthetic product and staff records. Do not import live company records without sanitizing.

Test scenarios
1. Attendance -> Fix missing entry / exit: date 2026-12-02, start 15:00, end 24:30, actual break 19:00-20:00, reason. For ¥1200 hourly base and premium base, expected worked 510 minutes, overtime 30, night 150, daily gross ¥11,100 before applicable allowance. Verify correction history, previous record, open shift closure, preview and payroll.
2. Staff -> existing attendance edit. Approved month is protected; reopen with reason, correct, review/revise approved wages, lock again. Approved gross never silently changes.
3. POS 500 PCS, hold/resume, sale and partial returns. Confirm refunds independently. Exchange is a two-step refund/new sale. Credit/partial-payment returns remain unsupported.
4. Products -> Category/expiry (one expiry date per product; not lot tracking). Check purchases, weighted average purchase cost rounded to whole yen, stock movements, transfers between branches.
5. Expenses -> Cash method: verify daily drawer total. Legacy expenses without payment method are not treated as cash.
6. Finance -> initialize bank and vault; test transfers, outflows and reconciliation. These are recorded/manual management balances, not connected bank balances or a statutory balance sheet. Cash drawer must still be opened/count reconciled per day. Report cash flows and assets/payables are partial estimates.
7. HR -> create/cancel a planned shift or leave. Schedule is separate from actual attendance and does not automatically pay leave.
8. Settings -> English/Japanese/Nepali menu labels; underlying legacy screens remain mostly English.
9. Backup -> encrypted snapshots on this device while owner signed in and synced; up to 7 daily snapshots. Export snapshots as JSON before changing passwords/devices. Restore is explicit and replaces test data, not a merge.
10. Verify same TEST account on separate browser/device, portal data, cloud conflicts, printer, and security permissions. Partial return projections in existing server-side branch portal may need a backend update. No backend migration was applied.

Validation: JS syntax check and mocked DOM / device data tests passed:
- render of 17 owner modules, overnight attendance calculation, create/edit/missed checkout, payroll lock
- hold/resume bulk cart, partial return sums, net report, refund cash balance
- stock transfer, cash expense & vault transfer, weighted purchase cost, HR schedule,
  owner guards and legacy schema render compatibility.
Actual Chromium integration could not run because the installed browser executable was missing.
Live cloud, backup encryption persistence, access rules, and real phone UI have not been verified.
Do not release to production until integration and migration tests pass.
