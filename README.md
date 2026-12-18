# AI Creator Business Manager

A responsive single-page business dashboard for AI film / short-drama production.

## Current implementation
- Browser IndexedDB persistence (records remain in the browser profile/device).
- Content asset inventory and production pipeline.
- Separate analytics rows for each platform publication.
- Finance ledger with revenue, expense, recurring revenue, cash receipts/payments, gross margin and net result.
- Team members and task assignments.
- Performance scorecard, low-view / overdue / inventory alerts.
- JSON backup/restore and CSV exports.
- Responsive layout and light/dark theme.

## Important limitations
This version is a functional browser-local MVP, not yet a shared multi-user cloud database. It does not yet include administrator authentication, server-side role permissions, Google Sheets sync, or Meta/YouTube OAuth/API sync. Do not enter confidential financial data on a shared/public device. Export a JSON backup regularly. Platform data must be manually entered or imported into the application after the CSV import workflow is completed; use the Add analytics form for now.

## Next production step
Connect a managed database (e.g. Supabase/Postgres) and authentication, then implement server-side APIs and platform OAuth. This requires the owner's database project credentials and approved Meta/Google developer app credentials. Social metrics are never fabricated.
