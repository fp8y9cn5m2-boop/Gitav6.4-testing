GITA GLOBAL V7.0 PRODUCTION - release candidate
================================================
Prepared from the V7.0 TEST build and original V6.7.5 PRODUCTION configuration.
No live database was contacted, migrated, reset or modified while preparing this ZIP.
This package uses the existing live Supabase project and existing production offline
journal settings, preserving the existing login and pending-draft identity.

Before deployment:
1. Finish and sync all changes on every active device using V6.7.5.
2. Export and independently verify a complete production JSON backup.
3. Retain the V6.7.5 files for rollback. Complete TEST scenarios first using
   synthetic data; do not restore test data into production.
4. Only after approval, replace index.html, sw.js, manifest.json and icon.png
   in the existing production hosting repository. Do not edit or reset cloud tables.
5. Confirm owner sign-in, branch data and counts after deployment. If in doubt,
   stop transactions and investigate. Do not restore or downgrade after new V7
   transactions without a migration/rollback plan: older versions ignore new fields.

Attendance: owner-only corrections, missed clock-out, next-day time, correction
history, payroll lock and explicit reapproval. Existing approved wages remain intact.
Financial screens are management estimates; full statutory balance sheet, complete
localization, credit/partial-payment returns, and server portal support for partial
returns are incomplete. Device backup encryption/persistence, mobile browser and
live cloud synchronization still require integration testing.
Do not treat this candidate as production-validated before completing those checks.
