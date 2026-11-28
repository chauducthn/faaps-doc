# Admin API

All endpoints below require an authenticated session with the role `ADMIN`. Requests
that change data must send the session cookie and the CSRF token obtained from
`/api/auth/csrf`.

## Contents

1. [Accounts](#1-accounts)
2. [Advisor Assignment](#2-advisor-assignment)
3. [Dashboard and Appointments](#3-dashboard-and-appointments)
4. [AI Reports](#4-ai-reports)
5. [Majors](#5-majors)
6. [Courses](#6-courses)
7. [Academic Rules](#7-academic-rules)

---

## 1. Accounts

| Method | URL | Purpose |
| --- | --- | --- |
| GET | `/api/admin/users?role=STUDENT&status=ACTIVE&majorId=uuid&search=&page=0&size=20&sort=createdAt,desc` | List accounts with filtering and pagination. `majorId` is optional and returns only Student accounts in that major. |
| GET | `/api/admin/users/{id}` | Account details and existing academic information. |
| PATCH | `/api/admin/users/{id}/status` | Change status with body `{"status":"SUSPENDED"}` or `ACTIVE`. |
| POST | `/api/admin/users/status` | Bulk action with `{"userIds":["uuid"],"status":"SUSPENDED"}`. |

User Accounts are read-only with respect to profile information. The system does not
store or serve avatar images; the interface renders initials derived from the user's
name.

## 2. Advisor Assignment

| Method | URL | Purpose |
| --- | --- | --- |
| GET | `/api/admin/assignments/advisors` | Advisors and the number of students they currently supervise. |
| GET | `/api/admin/assignments/advisors/{advisorId}` | Advisor details and current students. |
| GET | `/api/admin/assignments/cohorts` | Cohort list, derived from `curriculum_versions.version`. |
| GET | `/api/admin/assignments/students?cohort=K17&unassignedOnly=true` | Students grouped by cohort. |
| GET | `/api/admin/assignments/students/{studentId}/history` | Advisor assignment history for a student. |
| POST | `/api/admin/assignments/assign` | Assign or transfer an advisor: `{"studentIds":["uuid"],"advisorId":"uuid"}`. |
| POST | `/api/admin/assignments/auto-assign/preview` | Preview the expected distribution: `{"cohort":"K17","advisorIds":["uuid"]}`. |
| POST | `/api/admin/assignments/auto-assign/confirm` | Confirm the distribution against the current data. |

Preview does not reserve a slot. Confirm locks the students and advisors, and assigns
only students who do not yet have an advisor. Transferring an advisor records the
history, moves open advising requests, cancels future scheduled sessions of the
previous advisor, and notifies the students.

For the full contract, including cohort-based assignment and notification handling,
see [advisor-assignment-api.md](advisor-assignment-api.md).

## 3. Dashboard and Appointments

| Method | URL | Purpose |
| --- | --- | --- |
| GET | `/api/admin/majors` | List of `{id, code, name}` for the major filter. |
| GET | `/api/admin/dashboard/accounts` | Counts of Student, Advisor, and cohort accounts. |
| GET | `/api/admin/dashboard/new-students?startMonth=2025-07&endMonth=2026-06&majorId=uuid` | Count of new Student accounts per month. `majorId` is optional. |
| GET | `/api/admin/appointments?status=SCHEDULED&search=&page=0&size=20` | Appointment list. |
| GET | `/api/admin/appointments/summary` | Totals grouped by status. |
| GET | `/api/admin/appointments/{id}` | Read-only appointment details. |

Appointment statistics currently read from the `advising_sessions` table, which uses
the `SCHEDULED` status and does not yet implement the finalized 30-minute booking
model.

## 4. AI Reports

Before calling the AI report endpoints, the DBA must run
`sql/2026-10-15_admin_ai_reports.sql` against the `faaps` database using an account
that has permission to create tables. The migration creates one ticket per reported
conversation, with one or more reported responses attached to that ticket.

| Method | URL | Purpose |
| --- | --- | --- |
| GET | `/api/admin/ai-reports?status=PENDING&search=&page=0&size=20` | Report list. The dashboard calls it with `PENDING`. |
| GET | `/api/admin/ai-reports/{id}` | Report, the full conversation, the flagged responses, and the RAG sources. |
| POST | `/api/admin/ai-reports/{id}/resolve` | Body `{"status":"RESOLVED","resolutionNote":"..."}`. Also supports `DISMISSED`. |

## Response Conventions

List APIs return `items`, `page`, `size`, `totalElements`, and `totalPages`. Data
created by students through the Student API is not included in these Admin endpoints.

---

## 5. Majors

| Method | URL | Purpose |
| --- | --- | --- |
| GET | `/api/admin/majors/paged?cohort=&status=ACTIVE&search=&page=0&size=20&sort=createdAt,desc` | Major list with cohort, status, and pagination filters. |
| GET | `/api/admin/majors/{id}` | Major details. |
| POST | `/api/admin/majors` | Create a major: `{"code":"SE","name":"Software Engineering","totalCredits":140,"durationYears":4.0,"status":"ACTIVE","cohort":"K18"}`. |
| PUT | `/api/admin/majors/{id}` | Update major information. |
| DELETE | `/api/admin/majors/{id}` | Delete a major, subject to student and curriculum references. |
| POST | `/api/admin/majors/bulk-delete` | Bulk delete: `{"ids":["uuid"]}`. |

## 6. Courses

| Method | URL | Purpose |
| --- | --- | --- |
| GET | `/api/admin/courses?search=&status=ACTIVE&categoryId=&page=0&size=20&sort=code,asc` | Course list. |
| GET | `/api/admin/courses/categories` | Course categories. |
| GET | `/api/admin/courses/{id}` | Course details with the list of prerequisites and equivalents. |
| POST | `/api/admin/courses` | Create a course with prerequisites. |
| PUT | `/api/admin/courses/{id}` | Update a course and its prerequisites. |
| DELETE | `/api/admin/courses/{id}` | Delete a course, subject to prerequisite and curriculum references. |
| POST | `/api/admin/courses/bulk-delete` | Bulk delete courses. |
| POST | `/api/admin/courses/import/preview` | Upload an Excel file (`.xlsx`) to validate the schema and duplicate codes, and return a preview with errors. |
| POST | `/api/admin/courses/import/confirm` | Confirm and persist the valid courses to the database. |

## 7. Academic Rules

| Method | URL | Purpose |
| --- | --- | --- |
| GET | `/api/admin/academic-rules?search=&status=ACTIVE&policyType=&curriculumVersionId=&page=0&size=20` | Academic rule list. |
| GET | `/api/admin/academic-rules/types` | Supported academic rule types. |
| GET | `/api/admin/academic-rules/{id}` | Academic rule details. |
| POST | `/api/admin/academic-rules` | Create a rule for a curriculum version. |
| PUT | `/api/admin/academic-rules/{id}` | Update an academic rule. |
| PATCH | `/api/admin/academic-rules/{id}/status` | Toggle the active state: `{"isActive":true}`. |
| DELETE | `/api/admin/academic-rules/{id}` | Delete an academic rule. |
