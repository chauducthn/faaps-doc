# Admin Review Changes (2026-10-20)

Historical notes.

The admin handover design described below was removed on 2026-10-26. The current
system has one Admin account in `admin_account`. Use
`sql/2026-10-26_single_admin_account.sql` for an existing database.

## Changes

| Area | Change |
| --- | --- |
| User Accounts | Read-only. The list omits `createdAt`, while the detail view still shows it. Avatar fields, APIs, S3 integration, and the `users.avatar_url` column were removed across DB, backend, and frontend. |
| Admin accounts | Multiple Admin accounts may exist, but only the Admin referenced by `admin_control.current_admin_id` can operate. A handover records the outgoing and incoming Admin, the date, notes, and the actor, then changes the singleton and invalidates the old Admin session on the next request. |
| Advisor schedule | Set in Advisor Assignment Details. `GET/PUT /api/admin/advisors/{advisorId}/schedule` stores ISO weekdays (`1` Monday through `7` Sunday) and `assignmentStartDate`. The start date is recorded metadata only: it does not retroactively alter existing assignments and does not block manual or automatic assignment. |

## Migrations for an Existing Database

Apply these in order:

1. `sql/2026-10-20_admin_handovers_advisor_schedule.sql`
2. `sql/2026-10-21_single_active_admin_up.sql`

The second migration creates `admin_control`, renames the notification recipient
column, and removes `users.avatar_url`.

Do not apply the entire base schema to RDS.
