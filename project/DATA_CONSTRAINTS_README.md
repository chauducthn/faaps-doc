# FAAPS Data Field Constraints and Business Rules

Reference of all field-level constraints, enums, uniqueness rules, cross-field business
rules, and delete guards across `faaps-be` and `faaps-fe`.

For exact regex patterns, see [REGEX_README.md](./REGEX_README.md).

## Contents

1. [Contents](#contents)
2. [1. Majors (`majors`)](#1-majors-majors)
3. [2. Cohorts and Curriculums (`curriculum_versions` and `curriculum_courses`)](#2-cohorts-and-curriculums-curriculum_versions-and-curriculum_courses)
4. [3. Semesters (`semesters`)](#3-semesters-semesters)
5. [4. Courses and Relations (`courses`, `course_prerequisites`)](#4-courses-and-relations-courses-course_prerequisites)
6. [5. Users, Auth, Students and Advisors (`users`, `students`, `advisors`)](#5-users-auth-students-and-advisors-users-students-advisors)
7. [6. Academic Rules (`academic_policies`)](#6-academic-rules-academic_policies)
8. [7. AI Configuration (`ai_configurations`)](#7-ai-configuration-ai_configurations)
9. [8. Advising and Appointments](#8-advising-and-appointments)
10. [9. Student Study and Learning Plans](#9-student-study-and-learning-plans)
11. [10. Excel Import Rules](#10-excel-import-rules)
12. [11. System: Database Reset (`/api/admin/database/reset`)](#11-system-database-reset-apiadmindatabasereset)
---

## 1. Majors (`majors`)

| Field | Required | Type / Format | Constraints and Default |
| --- | --- | --- | --- |
| `code` | Yes | String (max 50 DB, 2-6 FE) | Uppercase, `^[A-Z][A-Z0-9]{1,5}$` (for example `SE`, `AI`, `IA`, `SS`, `DS`, `CS`) |
| `name` | Yes | String | 1-255 characters |
| `totalCredits` | Yes | Integer | `> 0` (BE default `140`, FE modal default `144`) |
| `durationYears` | Yes | Decimal | `> 0` (BE default `4.0`, FE modal default `3.5`) |
| `status` | No | Enum | `ACTIVE` \| `DRAFT` \| `INACTIVE` (default `ACTIVE`) |
| `description` | No | Text | Optional |

**Business and integrity rules**

- **Uniqueness**: a unique composite `(code, name)` (`uq_majors_code_name`). One major
  code may have multiple distinct major names.
- **Delete guard**: a major cannot be deleted if it is referenced by any `students` or
  `curriculum_versions`.

---

## 2. Cohorts and Curriculums (`curriculum_versions` and `curriculum_courses`)

| Field | Required | Type / Format | Constraints and Default |
| --- | --- | --- | --- |
| `majorId` | Yes | UUID | Must exist in `majors` |
| `version` (Cohort) | Yes | String (max 50 DB, 3 FE) | Uppercase `^K(0[1-9]\|[1-9]\d)$` (for example `K18`, `K19`, `K20`) |
| `name` | Yes | String | 2-255 characters |
| `effectiveFromSemesterId` | Yes | UUID | Must exist in `semesters` |
| `effectiveToSemesterId` | Yes (FE), Optional (BE) | UUID | Must exist in `semesters` |
| `status` | Yes | Enum | `ACTIVE` \| `INACTIVE` (default `ACTIVE`) |
| `isCurrent` | Yes | Boolean | Only allowed to be `true` when `status = ACTIVE`. At most one current cohort per `majorId`; setting `true` clears the previous current cohort. |
| `description` | No | Text | Max 2,000 characters |

**Cross-field rules**

- The end semester cannot be before the start semester.
- The end semester cannot be in the past (`end_date >= LocalDate.now()` on BE,
  `ordinal >= currentSemesterOrdinal()` on FE).
- The end semester must be at least **9 terms** after the start semester
  (`MIN_END_TERM_GAP = 9`).

**Curriculum course rules (`curriculum_courses`)**

- `courseIds`: 1-100 unique non-null UUIDs per add call. Every course must exist and
  have `status = ACTIVE`.
- `semesterNumber` (Term): `0..12` on the BE API, `0..9` in the UI and in the Excel
  import.
- **Major credit limit**: the sum of credits for courses in `Term > 0`, excluding the
  prep and non-credit prefixes `PHE`, `VOV`, `GDQP`, `OTP`, `TMI`, `TPI`, `PEN`, `TRS`,
  and `LUK`, cannot exceed `majors.total_credits`.
- A duplicate `(curriculum_version_id, course_id)` is rejected.

**Delete guard**: a curriculum version cannot be deleted if it is referenced by
`students`, `graduation_checks`, `curriculum_courses`, `academic_policies`,
`graduation_requirements`, or `cohort_advisors`.

---

## 3. Semesters (`semesters`)

| Field | Required | Type / Format | Constraints |
| --- | --- | --- | --- |
| `code` | Yes | String | Unique, `^(SP\|SU\|FA)\d{4}$` (case-insensitive, stored uppercase) |
| `name` | Yes | String | Non-blank, max 100 characters (for example `Fall 2026`) |
| `startDate` | Yes | ISO Date (`YYYY-MM-DD`) | Non-null |
| `endDate` | Yes | ISO Date (`YYYY-MM-DD`) | Must be strictly after `startDate` (`endDate > startDate`) |

---

## 4. Courses and Relations (`courses`, `course_prerequisites`)

| Field | Required | Type / Format | Constraints and Default |
| --- | --- | --- | --- |
| `code` | Yes | String | Unique, 1-50 characters, FLM-compatible pattern (for example `CSD201`, `SSL101c`, `PEN`, `PHE_COM*1`, `IoT_GRA_ELE`, `NWC203c/NWC204`). Preserves case. |
| `name` | Yes | String | 3-255 characters |
| `credits` | Yes | Integer | BE: `0..30`. FE and catalogue rule: `{0, 2, 3, 4, 6, 9, 10, 12}` |
| `categoryId` | Yes | UUID | Must exist in `course_categories`. The seven default FLM knowledge blocks are `PREP`, `GEN`, `FOUND`, `CORE`, `SPEC`, `OJT`, `CAP`; the local seed also keeps `MATH` (foundational mathematics) because the seeded courses already point at it. |
| `status` | No | Enum | `ACTIVE` \| `INACTIVE` (default `ACTIVE`) |
| `materialLink` | No | URL | Max 500 characters. Empty or a valid `http://` / `https://` URL. |
| `prerequisiteIds` | No | List of UUID | Valid active courses. No self-reference and **no circular dependency cycles**. |

**Course relation rules (`addCourseRelationSchema`)**

| Field | Constraint |
| --- | --- |
| `kind` | `PREREQUISITE` \| `REPLACEMENT` |
| `groupNo` | Integer `1..20` |
| `minimumScore` | Optional number `0..10` (DB default `5.00`) |

**Delete guard**: a course cannot be deleted if it is referenced as a prerequisite by
another course or included in any `curriculum_courses`.

---

## 5. Users, Auth, Students and Advisors (`users`, `students`, `advisors`)

| Field | Required | Type / Format | Constraints and Rules |
| --- | --- | --- | --- |
| `fullName` | Yes | String | 2-255 characters |
| `email` | Yes | Email | Unique, max 255 characters. Student accounts use `@fpt.edu.vn`, Advisor accounts use `@fe.edu.vn`. |
| `password` (Registration) | Yes | String | 8-72 characters. Must contain a lowercase letter, an uppercase letter, a digit, and a special character. |
| `password` (Reset / Change) | Yes | String | 8-72 characters. At least one letter and one digit. |
| `phone` | Yes (Registration), No (Profile) | String | Max 20 characters. Vietnamese mobile `^0[35789]\d{8}$` (10 digits). |
| `status` | Yes | Enum | `ACTIVE` \| `INACTIVE`. An admin account cannot be deactivated or deleted by that same admin. |
| `role` | Yes | Enum | `ADMIN` \| `ADVISOR` \| `STUDENT` |
| `studentCode` | Yes (Student) | String (max 20) | Unique, uppercase `^[A-Z]{2}(0[1-9]\|1\d\|2[0-2])\d{4}$` (for example `SE190001`) |
| `dateOfBirth` | Yes (Student Registration / Onboarding) | ISO Date | A valid past calendar date. Minimum age **17 years** (`MIN_STUDENT_AGE = 17`). |
| `advisorCode` | Auto (Advisor) | String (max 50) | Derived from the email prefix before `@` during admin account creation, or `^ADV\d{3}$`. |
| `maxAdvisees` | No (Advisor) | Integer | Positive (`> 0`) |

---

## 6. Academic Rules (`academic_policies`)

| Field | Required | Type / Format | Constraints |
| --- | --- | --- | --- |
| `ruleName` | Yes | String | 1-120 characters |
| `policyType` | Yes | Enum | `ADVANCED_STUDY` \| `RETAKE` \| `MAX_CREDITS_PER_SEMESTER` \| `MIN_CREDITS_PER_SEMESTER` \| `COURSE_REPEAT_LIMIT` \| `GPA_WARNING` \| `ACADEMIC_PROBATION` \| `OTHER` |
| `condition` | Yes | JSON Object | A valid non-empty JSON object (`{ ... }`, not an array or null) |
| `restriction` | No | JSON Object | Optional JSON object |
| `priority` | No | Integer | `0..1000` |
| `grade` | No | Number | `0..1000` (optional, nullable) |
| `description` | No | String | Max 2,000 characters |
| `status` | No | Enum | `DRAFT` \| `ACTIVE` \| `INACTIVE` |
| `approvalRequired` / `isActive` | No | Boolean | Optional |

---

## 7. AI Configuration (`ai_configurations`)

| Field | Required | Type / Format | Constraints |
| --- | --- | --- | --- |
| `name` | Yes | String | 2-100 characters |
| `provider` | Yes | Enum | `GEMINI` \| `OTHER` |
| `modelName` | Yes | String | 1-100 characters. Gemini models match `gemini-[a-zA-Z0-9.-]+`. |
| `purpose` | Yes | Enum | `CHAT` \| `EMBEDDING` \| `OCR` |
| `temperature` | No | Number | `0..2` |
| `maxTokens` | No | Integer | `64..32768` |
| `retrievalTopK` | No | Integer | `1..20` |
| `similarityThreshold` | No | Number | `0..1` (nullable) |
| `timeoutSeconds` | No | Integer | `5..120` |
| `dailyRequestLimit` | No | Integer | `1..1,000,000` (nullable) |
| `systemPrompt` | No | String | Max 8,000 characters |
| `fallbackMessage` | No | String | Max 2,000 characters |
| `apiKey` (secret) | Yes | String | 8-500 characters |

---

## 8. Advising and Appointments

| Entity and Field | Required | Constraints |
| --- | --- | --- |
| Advising Request - `title` | Yes | 5-255 characters |
| Advising Request - `description` | Yes | 10-10,000 characters |
| Advising Reply - `content` | Yes | 1-10,000 characters |
| Advisor Availability - `dayOfWeek` | Yes | Integer `1..7` |
| Advisor Availability - `startTime`, `endTime` | Yes | Non-blank time strings |
| Appointment Booking - `startTime`, `reason` | Yes | Non-blank |

---

## 9. Student Study and Learning Plans

| Entity and Field | Required | Constraints |
| --- | --- | --- |
| Study Plan - `semesterId`, `courseIds` | Yes | Non-null `semesterId` and non-empty `courseIds` |
| Learning Task - `title` | Yes | 1-255 characters |
| Learning Task - `description` | No | Max 10,000 characters |
| Learning Task - `dueDate` | No | A valid calendar date `YYYY-MM-DD` |
| Learning Task - `resourceUrl` | No | Max 1,000 characters. A valid `http://` or `https://` URL with a domain dot. |

---

## 10. Excel Import Rules

**File format**: `.xlsx`. Courses also accept `.xls` on the BE.

### Courses Import

| Column | Required | Notes |
| --- | --- | --- |
| `Course code` | Yes | |
| `Course name` | Yes | |
| `Credits` | Yes | |
| `Category` | Yes | |
| `Status` | No | `ACTIVE` or `INACTIVE`. Default `ACTIVE`. |
| `Material link` | No | |
| `Prerequisites` | No | Comma or semicolon separated codes. The cycle check is enforced. |

Duplicate course codes are rejected within the file and against the database.

### Majors, Cohorts, and Combined Import

Handled by `structureImport.ts` and `AdminStructureImportService`.

- Four auto-detected modes are supported: `major_only`, `cohort_only`, `major_cohort`,
  and `major_cohort_curriculum`.
- The `Majors` tab rejects files containing a `Course code` column. Those files must
  be uploaded through the `Cohorts` tab.
- Existing Majors and Cohorts are reused (upsert). Courses in the
  `major_cohort_curriculum` mode must already exist and be `ACTIVE` in the course
  pool.
- `Is current` accepts `YES`, `NO`, `TRUE`, `FALSE`, `1`, and `0`. It cannot be `YES`
  when `Cohort status = INACTIVE`.
- `Term` must be an integer `0..9`. Non-prep credits per cohort must not exceed the
  major's `totalCredits`.

---

## 11. System: Database Reset (`/api/admin/database/reset`)

- Restricted to the role `ADMIN`.
- Requires the request body `{ "confirmation": "RESET" }`, matched case-insensitively.
- Wipes all operational tables in a single transaction. It preserves **only** the
  signed-in admin account (`users`, `admin_account`, and the `refresh_tokens` of the
  current admin), plus `roles` and `course_categories`.
