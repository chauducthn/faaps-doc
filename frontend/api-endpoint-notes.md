# FAAPS API Endpoint Reference

Complete inventory of the HTTP endpoints exposed by the FAAPS backend, grouped by
domain and by the controller that serves them.

## Conventions

- Every endpoint is served under the `/api` prefix by default. A small number of
  routes are also registered without the prefix, so both forms are listed where they
  exist.
- State-changing requests (`POST`, `PUT`, `PATCH`, `DELETE`) require an authenticated
  session and the CSRF token from `/api/auth/csrf`.
- The `Method` and `Path` columns below are the canonical form. Where a route is
  registered twice, the `/api`-prefixed path is the canonical one.
- Endpoint semantics and payload shapes are documented separately in
  [backend/ADMIN_API.md](../backend/ADMIN_API.md) and
  [backend/advisor-assignment-api.md](../backend/advisor-assignment-api.md).

## Contents

1. [System and Health](#system-and-health)
2. [Authentication and Registration](#authentication-and-registration)
3. [Admin: Users and Accounts](#admin-users-and-accounts)
4. [Admin: Academic Structure](#admin-academic-structure)
5. [Admin: Academic Rules](#admin-academic-rules)
6. [Admin: Advisor Assignment](#admin-advisor-assignment)
7. [Admin: AI Configuration and Reports](#admin-ai-configuration-and-reports)
8. [Student: Profile and Onboarding](#student-profile-and-onboarding)
9. [Student: Academic Records](#student-academic-records)
10. [Student: Study Plans and Learning Plans](#student-study-plans-and-learning-plans)
11. [Student: Appointments](#student-appointments)
12. [Student: AI](#student-ai)
13. [Student: Advising](#student-advising)
14. [Student: Notifications](#student-notifications)
15. [Advisor: Profile and Students](#advisor-profile-and-students)
16. [Advisor: Appointments](#advisor-appointments)
17. [Advisor: Advising](#advisor-advising)
18. [Advisor: Study Plans](#advisor-study-plans)
19. [Advisor: Availability](#advisor-availability)
20. [Advisor: Notifications](#advisor-notifications)
21. [Admin: Notifications](#admin-notifications)
---

## System and Health

### Health

| Method | Path |
| --- | --- |
| GET | `/api/health` |

## Authentication and Registration

### Authentication

| Method | Path |
| --- | --- |
| POST | `/api/auth/refresh` |
| POST | `/api/auth/login` |
| POST | `/api/auth/admin/login` |
| GET | `/api/auth/me` |
| GET | `/api/auth/csrf` |

### Student Registration

| Method | Path |
| --- | --- |
| POST | `/api/auth/register` |
| GET | `/api/auth/register/curriculums` |

## Admin: Users and Accounts

### Admin User Management

| Method | Path |
| --- | --- |
| POST | `/api/admin/users/{id}/reset-password` |
| POST | `/admin/users/status` |
| POST | `/admin/users/reset-password` |
| GET | `/admin/users` |
| PATCH | `/api/admin/users/{id}/status` |
| PATCH | `/admin/users/{id}/role` |
| GET | `/api/admin/users/{id}` |

### Dashboard and Appointments

| Method | Path |
| --- | --- |
| GET | `/api/admin/majors` |
| GET | `/api/admin/dashboard/new-students` |
| GET | `/api/admin/dashboard/accounts` |
| GET | `/api/admin/appointments` |
| GET | `/api/admin/appointments/{id}` |
| GET | `/api/admin/appointments/summary` |

## Admin: Academic Structure

### Semesters

| Method | Path |
| --- | --- |
| PUT | `/api/admin/semesters/{id}` |
| GET | `/api/admin/semesters` |

### Majors

| Method | Path |
| --- | --- |
| GET | `/api/admin/majors/{id}` |
| POST | `/api/admin/majors` |
| POST | `/api/admin/majors/bulk-delete` |
| GET | `/api/admin/majors/paged` |

### Curriculum Versions

| Method | Path |
| --- | --- |
| GET | `/api/admin/curriculums/{id}` |
| GET | `/api/admin/curriculums` |
| POST | `/api/admin/curriculums/{id}/import/preview` |
| POST | `/api/admin/curriculums/{id}/import/confirm` |
| GET | `/api/admin/curriculums/{id}/courses` |
| PATCH | `/api/admin/curriculums/{id}/status` |
| DELETE | `/api/admin/curriculums/{id}/courses/{courseId}` |

### Cohorts

| Method | Path |
| --- | --- |
| GET | `/api/admin/cohorts/{id}` |
| GET | `/api/admin/cohorts` |

### Courses

| Method | Path |
| --- | --- |
| GET | `/api/admin/courses/{id}` |
| PUT | `/api/admin/courses/{id}/relations/{relationId}` |
| GET | `/api/admin/courses` |
| GET | `/api/admin/courses/{id}/relations` |
| POST | `/api/admin/courses/import/preview` |
| POST | `/api/admin/courses/import/errors.xlsx` |
| POST | `/api/admin/courses/import/confirm` |
| POST | `/api/admin/courses/bulk-delete` |

### Course Categories

| Method | Path |
| --- | --- |
| GET | `/api/admin/course-categories` |

## Admin: Academic Rules

### Academic Rules

| Method | Path |
| --- | --- |
| GET | `/api/admin/academic-rules/{id}` |
| GET | `/api/admin/academic-rules` |
| PATCH | `/api/admin/academic-rules/{id}/status` |
| GET | `/api/admin/academic-rules/types` |

## Admin: Advisor Assignment

### Advisor Assignment (Legacy)

| Method | Path |
| --- | --- |
| POST | `/api/admin/assignments/unassign` |
| POST | `/api/admin/assignments/unassign/preview` |
| POST | `/api/admin/assignments/auto-assign/preview` |
| POST | `/api/admin/assignments/auto-assign/confirm` |
| POST | `/api/admin/assignments/auto-assign/cohort/preview` |
| POST | `/api/admin/assignments/auto-assign/cohort/confirm` |
| POST | `/api/admin/assignments/assign` |
| POST | `/api/admin/assignments/assign/preview` |
| GET | `/api/admin/assignments/students` |
| GET | `/api/admin/assignments/students/{studentId}/history` |
| GET | `/api/admin/assignments/cohorts` |
| GET | `/api/admin/assignments/advisors` |
| GET | `/api/admin/assignments/advisors/{advisorId}` |

### Advisor Assignment Workflow

| Method | Path |
| --- | --- |
| POST | `/api/admin/assignments/cohorts/{cohortId}/preview` |
| POST | `/api/admin/assignments/cohorts/{cohortId}/assign` |
| PATCH | `/api/admin/assignments/advisors/{advisorId}/limit` |
| GET | `/api/admin/assignments/unassigned` |
| GET | `/api/admin/assignments/summary` |
| GET | `/api/admin/assignments/advisors/by-cohort` |

### Cohort Advisor Pool

| Method | Path |
| --- | --- |
| GET | `/api/admin/assignments/cohorts/{cohortId}/advisors` |

### Advisor Schedule

| Method | Path |
| --- | --- |
| GET | `/api/admin/advisors/{advisorId}/schedule` |

## Admin: AI Configuration and Reports

### AI Configurations

| Method | Path |
| --- | --- |
| GET | `/admin/ai-configurations/{id}` |
| POST | `/api/admin/ai-configurations/{id}/secret` |
| GET | `/api/admin/ai-configurations` |
| GET | `/api/admin/ai-configurations/presets` |
| GET | `/api/admin/ai-configurations/performance` |

### AI Response Reports

| Method | Path |
| --- | --- |
| POST | `/admin/ai-reports/{id}/resolve` |
| GET | `/admin/ai-reports/{id}` |
| GET | `/api/admin/ai-reports` |

### AI Performance

| Method | Path |
| --- | --- |
| GET | `/admin/ai-performance` |

## Student: Profile and Onboarding

### Student Academic Profile

| Method | Path |
| --- | --- |
| PUT | `/api/student/profile/curriculum` |
| GET | `/api/student/profile` |
| GET | `/student/transcript` |
| GET | `/student/progress` |
| GET | `/api/student/curriculum/courses` |
| GET | `/api/student/curriculum` |
| GET | `/api/student/courses/{id}` |
| GET | `/api/student/courses` |

### Student Onboarding

| Method | Path |
| --- | --- |
| PUT | `/api/student/onboarding` |
| GET | `/api/student/onboarding/curriculums` |

### Student Advisor Lookup

| Method | Path |
| --- | --- |
| GET | `/api/student/advisor` |

## Student: Academic Records

### Transcript Import

| Method | Path |
| --- | --- |
| POST | `/api/student/transcript/imports/{id}/confirm` |
| POST | `/api/student/transcript/imports/preview` |
| GET | `/api/student/transcript/imports` |
| GET | `/api/student/transcript/imports/{id}` |
| GET | `/api/student/transcript/imports/{id}/errors.xlsx` |

### Universal Import

| Method | Path |
| --- | --- |
| POST | `/api/imports/preview` |
| POST | `/api/imports/confirm` |
| GET | `/api/imports/transcripts/{id}/errors.xlsx` |

## Student: Study Plans and Learning Plans

### Study and Learning Plans

| Method | Path |
| --- | --- |
| GET | `/api/student/study-plans` |
| POST | `/api/student/study-plans/{id}/submit` |
| GET | `/api/student/course-learning-plans` |
| PATCH | `/api/student/course-learning-plans/{planId}/tasks/{taskId}` |
| GET | `/api/student/study-plans/{id}` |
| GET | `/api/student/study-plans/{id}/versions` |
| GET | `/api/student/study-plans/{id}/validate` |
| GET | `/api/student/semesters` |
| GET | `/api/student/course-learning-plans/{id}` |
| GET | `/api/student/course-learning-plans/{id}/versions` |

## Student: Appointments

### Student Appointments

| Method | Path |
| --- | --- |
| GET | `/api/student/appointments` |
| GET | `/api/student/appointments/{id}` |

### Appointment Slots

| Method | Path |
| --- | --- |
| PUT | `/api/appointments/{id}/reschedule` |
| PUT | `/appointments/{id}/cancel` |
| GET | `/api/appointments/available-slots` |

## Student: AI

### AI Assistant

| Method | Path |
| --- | --- |
| GET | `/api/student/ai/roadmap` |
| GET | `/api/student/ai/conversations/{id}/messages` |
| GET | `/student/ai/conversations` |
| PATCH | `/api/student/ai/messages/{id}/feedback` |

## Student: Advising

### Student Advising Requests

| Method | Path |
| --- | --- |
| POST | `/student/advisor-assignment-requests` |
| POST | `/api/student/advising-requests` |
| GET | `/student/advisor-assignment` |

### Student Advising Messages

| Method | Path |
| --- | --- |
| POST | `/api/student/advising-requests/{id}/messages` |
| GET | `/api/student/advising-requests` |
| PATCH | `/student/advising-requests/{id}/cancel` |
| GET | `/student/advising-requests/{id}` |

## Student: Notifications

### Student Notifications

| Method | Path |
| --- | --- |
| PATCH | `/api/student/notifications/{id}/read` |
| PATCH | `/api/student/notifications/read-all` |
| GET | `/api/student/notifications` |
| GET | `/api/student/notifications/unread-count` |

## Advisor: Profile and Students

### Advisor Profile

| Method | Path |
| --- | --- |
| GET | `/api/advisor/profile` |

### Advisor Student List

| Method | Path |
| --- | --- |
| GET | `/api/advisor/students` |
| GET | `/api/advisor/students/{studentId}` |

## Advisor: Appointments

### Advisor Appointments

| Method | Path |
| --- | --- |
| PUT | `/api/advisor/appointments/{id}/status` |
| GET | `/api/advisor/appointments/{id}` |
| GET | `/advisor/appointments` |

## Advisor: Advising

### Advisor Advising Requests

| Method | Path |
| --- | --- |
| PUT | `/api/advisor/requests/{id}/status` |
| PUT | `/api/advisor/advising-requests/{id}/status` |
| POST | `/advisor/advising-requests/{id}/messages` |
| POST | `/advisor/requests/{id}/messages` |
| GET | `/api/advisor/advising-requests/{id}` |
| GET | `/api/advisor/requests/{id}` |
| GET | `/api/advisor/requests` |
| GET | `/api/advisor/advising-requests` |

## Advisor: Study Plans

### Advisor Study Plan Review

| Method | Path |
| --- | --- |
| POST | `/api/advisor/study-plans/{id}/decision` |
| GET | `/api/advisor/study-plans` |
| GET | `/api/advisor/study-plans/{id}` |

## Advisor: Availability

### Advisor Availability

| Method | Path |
| --- | --- |
| GET | `/advisor/availability` |

## Advisor: Notifications

### Advisor Notifications

| Method | Path |
| --- | --- |
| PATCH | `/api/advisor/notifications/{id}/read` |
| PATCH | `/api/advisor/notifications/read-all` |
| GET | `/api/advisor/notifications` |
| GET | `/api/advisor/notifications/unread-count` |

## Admin: Notifications

### Admin Notifications

| Method | Path |
| --- | --- |
| PATCH | `/api/admin/notifications/{id}/read` |
| PATCH | `/api/admin/notifications/read-all` |
| GET | `/api/admin/notifications` |
| GET | `/api/admin/notifications/unread-count` |
