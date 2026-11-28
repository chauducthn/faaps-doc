# Advisor Assignment API

Student requests for an advisor are actionable notifications, not advising tickets.
`notifications.related_student_id` identifies the student, and `resolved_at` is set
when an advisor is assigned. Reading a notification does not resolve it. Actual
academic advising stays in `advising_requests` and requires an assigned advisor.

`cohort_advisors` stores the pool of advisors selected for a specific
`curriculum_versions.id` (major plus cohort), including when there are no students
yet. Students who join later remain unassigned until an admin runs auto assign.

## Contents

1. [Database Migration](#1-database-migration)
2. [Student Endpoints](#2-student-endpoints)
3. [Admin Endpoints](#3-admin-endpoints)
4. [Notifications and WebSocket](#4-notifications-and-websocket)
5. [Error Handling](#5-error-handling)

---

## 1. Database Migration

For an existing MySQL database, run these additive migrations once, in this order:

1. `sql/2026-10-17_cohort_advisors_notifications.sql`
2. `sql/2026-10-17_advisor_assignment_audit.sql`

New databases use `sql/faaps_schema_mysql84.sql`.

Do not rerun the full schema on existing data.

---

## 2. Student Endpoints

| Method | URL | Description |
| --- | --- | --- |
| GET | `/api/student/advisor-assignment` | The assigned advisor, and whether an unresolved advisor request exists. |
| POST | `/api/student/advisor-assignment-requests` | Idempotent notification to admins. A student who already has an advisor cannot use it. |
| POST | `/api/student/advising-requests` | Body `{ "title": "...", "description": "..." }`. Requires an assigned advisor and sends an academic ticket to that advisor. |

---

## 3. Admin Endpoints

### Overview and Cohorts

| Method | URL | Description |
| --- | --- | --- |
| GET | `/api/admin/assignments/summary` | Total, assigned, unassigned, `pendingAdvisorRequests`, and counts by major-specific cohort. |
| GET | `/api/admin/assignments/unassigned?cohortId=UUID&search=...&hasPendingRequest=true&page=0&size=20` | Server-paginated unassigned students. Each row carries a `hasPendingRequest` flag. |
| GET | `/api/admin/assignments/advisors/by-cohort?cohortId=UUID&search=...&page=0&size=20` | Server-paginated advisor and cohort counts, including advisor contact and status fields. |
| GET | `/api/admin/assignments/cohorts/{cohortId}/advisors` | The configured advisor pool, even when the cohort has no students. |
| PUT | `/api/admin/assignments/cohorts/{cohortId}/advisors` | Body `{ "advisorIds": ["UUID", "UUID"] }`. Replaces the active pool, and `[]` clears it. |

### Students and Advisors

| Method | URL | Description |
| --- | --- | --- |
| GET | `/api/admin/assignments/students?cohortId=UUID&page=0&size=20&search=...` | All students for that major-specific curriculum version, assigned and unassigned. Includes `majorCode`, `advisorId`, `advisorName`, and `assignedDate`. |
| GET | `/api/admin/assignments/advisors/{advisorId}` | Advisor email, status, assigned students, all cohorts, and configured cohorts. |
| GET | `/api/admin/assignments/students/{studentId}/history` | Advisor code, assigning admin, exact assignment time, and notes. |

### Assignment Actions

| Method | URL | Description |
| --- | --- | --- |
| POST | `/api/admin/assignments/cohorts/{cohortId}/preview` | Body `{ "advisorId": "UUID" }`. Previews the assignment of currently unassigned students in the cohort. |
| POST | `/api/admin/assignments/cohorts/{cohortId}/assign` | Body `{ "advisorId": "UUID" }`. Assigns only unassigned students, and also adds the selected advisor to the cohort pool. |
| POST | `/api/admin/assignments/auto-assign/cohort/preview` | Body `{ "cohortId": "UUID" }`. Uses all active advisors in the stored pool. An optional `advisorIds` subset narrows the pool. Balances final total loads and returns `totalBefore`, `totalAfter`, and capacity warnings. |
| POST | `/api/admin/assignments/auto-assign/cohort/confirm` | Same body as the preview. A cohort without a configured pool returns `COHORT_ADVISORS_NOT_CONFIGURED`. |
| POST | `/api/admin/assignments/assign/preview` | Body `{ "studentIds": ["UUID"], "advisorId": "UUID" }`. Returns the future scheduled appointments affected by the reassignment. |
| POST | `/api/admin/assignments/assign` | Same body as the preview, plus `"acknowledgeAppointmentCancellation": true` if the preview reported appointments. Without the acknowledgement, the API returns HTTP 409 and does not change the assignment. Confirming reassigns the students and cancels those appointments. |
| PATCH | `/api/admin/assignments/advisors/{id}/limit` | Body `{ "maxAdvisees": 30 }`. Limits produce warnings, not hard blocks. |

---

## 4. Notifications and WebSocket

### Notification API

| Method | URL | Description |
| --- | --- | --- |
| GET | `/api/admin/notifications?unreadOnly=true&page=0&size=20` | Returns a page that includes `studentCode` and `cohortId`. |
| PATCH | `/api/admin/notifications/{id}/read` | Marks one notification as read. |
| PATCH | `/api/admin/notifications/read-all` | Marks all of the current admin's notifications as read. |

The pending request count is independent of the read state.

Notifications use `recipient_user_id` as the destination account. User and advisor
responses do not contain avatar fields, and the frontend renders initials instead.

### WebSocket

Admin clients connect to `/ws` using their authenticated HTTP session and subscribe
to `/user/queue/admin/notifications`.

- Only the current authenticated Admin can subscribe.
- A new advisor request publishes an `ADVISOR_REQUEST` event after the database
  transaction commits. The event contains `studentCode`, `cohortId`, and `createdAt`.
- On reconnect, reload `GET /api/admin/notifications`, because the in-process broker
  does not retain missed events or share them between multiple backend instances.

---

## 5. Error Handling

API errors use the following shape:

```json
{ "success": false, "code": "...", "message": "..." }
```

Conflict cases distinguish these codes:

| Code | Meaning |
| --- | --- |
| `ADVISOR_INACTIVE` | The selected advisor is not active. |
| `ADVISOR_NOT_IN_COHORT` | The selected advisor is not in the cohort pool. |
| `COHORT_ADVISORS_NOT_CONFIGURED` | The cohort has no configured advisor pool. |

---

## Migration Note

The legacy version-string auto-assignment endpoints remain for compatibility, but new
screens should use `cohortId` so that equal labels in different majors never mix
students.
