# FAAPS Data Field Constraints & Business Rules

Reference of all field-level constraints, enums, uniqueness rules, cross-field business rules, and delete guards across `FAAPS-backend` and `FAAPS-frontend`.
*(For exact regex patterns, see [REGEX_README.md](./REGEX_README.md).)*

---

## 1. Majors (`majors`)

| Field | Required | Type / Format | Constraints & Default |
|---|---|---|---|
| `code` | Yes | String (max 50 DB / 2–6 FE) | Uppercase, `^[A-Z][A-Z0-9]{1,5}$` (e.g. `SE`, `AI`, `IA`, `SS`, `DS`, `CS`) |
| `name` | Yes | String | 1–255 chars |
| `totalCredits` | Yes | Integer | `> 0` (BE default `140`, FE modal default `144`) |
| `durationYears` | Yes | Decimal | `> 0` (BE default `4.0`, FE modal default `3.5`) |
| `status` | No | Enum | `ACTIVE` \| `DRAFT` \| `INACTIVE` (default `ACTIVE`) |
| `description` | No | Text | Optional |

**Business & Integrity Rules**:
- **Uniqueness**: Unique composite `(code, name)` (`uq_majors_code_name`) — one major code can have multiple distinct major names.
- **Delete guard**: Cannot delete if referenced by any `students` or `curriculum_versions`.

---

## 2. Cohorts & Curriculums (`curriculum_versions` & `curriculum_courses`)

| Field | Required | Type / Format | Constraints & Default |
|---|---|---|---|
| `majorId` | Yes | UUID | Must exist in `majors` |
| `version` (Cohort) | Yes | String (max 50 DB / 3 FE) | Uppercase `^K(0[1-9]\|[1-9]\d)$` (e.g. `K18`, `K19`, `K20`) |
| `name` | Yes | String | 2–255 chars |
| `effectiveFromSemesterId` | Yes | UUID | Must exist in `semesters` |
| `effectiveToSemesterId` | Yes (FE) / Optional (BE) | UUID | Must exist in `semesters` |
| `status` | Yes | Enum | `ACTIVE` \| `INACTIVE` (default `ACTIVE`) |
| `isCurrent` | Yes | Boolean | Only allowed to be `true` when `status = ACTIVE`; at most 1 current cohort per `majorId` (setting `true` clears previous current) |
| `description` | No | Text | Max 2,000 chars |

**Cross-Field & Curriculum Course Rules**:
- **Start / End semester**:
  - `End semester` cannot be before `Start semester`.
  - `End semester` **cannot be in the past** (`end_date >= LocalDate.now()` on BE; `ordinal >= currentSemesterOrdinal()` on FE).
  - `End semester` must be at least **9 terms** after `Start semester` (`MIN_END_TERM_GAP = 9`).
- **Curriculum Courses (`curriculum_courses`)**:
  - `courseIds`: 1–100 unique non-null UUIDs per add call; every course must exist and have `status = ACTIVE`.
  - `semesterNumber` (Term): `0..12` on BE API (`0..9` in UI & Excel import).
  - **Major credit limit**: Sum of credits for courses in `Term > 0` (excluding prep/non-credit prefixes `PHE`, `VOV`, `GDQP`, `OTP`, `TMI`, `TPI`, `PEN`, `TRS`, `LUK`) **cannot exceed `majors.total_credits`**.
  - Duplicate `(curriculum_version_id, course_id)` is rejected.
- **Delete guard**: Cannot delete if referenced by `students`, `graduation_checks`, `curriculum_courses`, `academic_policies`, `graduation_requirements`, or `cohort_advisors`.

---

## 3. Semesters (`semesters`)

| Field | Required | Type / Format | Constraints |
|---|---|---|---|
| `code` | Yes | String | Unique, `^(SP\|SU\|FA)\d{4}$` (case-insensitive, stored uppercase) |
| `name` | Yes | String | Non-blank, max 100 chars (e.g. `Fall 2026`) |
| `startDate` | Yes | ISO Date (`YYYY-MM-DD`) | Non-null |
| `endDate` | Yes | ISO Date (`YYYY-MM-DD`) | Must be strictly after `startDate` (`endDate > startDate`) |

---

## 4. Courses & Relations (`courses`, `course_prerequisites`)

| Field | Required | Type / Format | Constraints & Default |
|---|---|---|---|
| `code` | Yes | String | Unique, 1–50 chars, FLM-compatible pattern (e.g. `CSD201`, `SSL101c`, `PEN`, `PHE_COM*1`, `IoT_GRA_ELE`, `NWC203c/NWC204`); preserves case |
| `name` | Yes | String | 3–255 chars |
| `credits` | Yes | Integer | BE: `0..30`; FE & Catalogue rule: `{0, 2, 3, 4, 6, 9, 10, 12}` |
| `categoryId` | Yes | UUID | Must exist in `course_categories` (`PREP`, `GEN`, `FOUND`, `CORE`, `SPEC`, `OJT`, `CAP`) |
| `status` | No | Enum | `ACTIVE` \| `INACTIVE` (default `ACTIVE`) |
| `materialLink` | No | URL | Max 500 chars; empty or valid `http://` / `https://` URL |
| `prerequisiteIds` | No | List\<UUID\> | Valid active courses; no self-reference; **no circular dependency cycles** |

**Course Relation Rules (`addCourseRelationSchema`)**:
- `kind`: `PREREQUISITE` \| `REPLACEMENT`
- `groupNo`: integer `1..20`
- `minimumScore`: optional number `0..10` (default `5.00` in DB)
- **Delete guard**: Cannot delete a course if it is referenced as a prerequisite by another course or included in any `curriculum_courses`.

---

## 5. Users, Auth, Students & Advisors (`users`, `students`, `advisors`)

| Field | Required | Type / Format | Constraints & Rules |
|---|---|---|---|
| `fullName` | Yes | String | 2–255 chars |
| `email` | Yes | Email | Unique, max 255 chars; Student accounts use `@fpt.edu.vn`, Advisor accounts use `@fe.edu.vn` |
| `password` (Registration) | Yes | String | 8–72 chars; must contain lowercase + uppercase + digit + special char |
| `password` (Reset / Change) | Yes | String | 8–72 chars; at least 1 letter + 1 digit |
| `phone` | Yes (Reg) / No (Profile) | String | Max 20 chars; Vietnamese mobile `^0[35789]\d{8}$` (10 digits) |
| `status` | Yes | Enum | `ACTIVE` \| `INACTIVE` (admin account cannot be deactivated/deleted by self) |
| `role` | Yes | Enum | `ADMIN` \| `ADVISOR` \| `STUDENT` |
| `studentCode` | Yes (Student) | String (max 20) | Unique, uppercase `^[A-Z]{2}(0[1-9]\|1\d\|2[0-2])\d{4}$` (e.g. `SE190001`) |
| `dateOfBirth` | Yes (Student Reg/Onboarding) | ISO Date | Valid past calendar date; minimum age **17 years** (`MIN_STUDENT_AGE = 17`) |
| `advisorCode` | Auto (Advisor) | String (max 50) | Derived from email prefix before `@` (admin account creation) or `^ADV\d{3}$` |
| `maxAdvisees` | No (Advisor) | Integer | Positive (`> 0`) |

---

## 6. Academic Rules (`academic_policies`)

| Field | Required | Type / Format | Constraints |
|---|---|---|---|
| `ruleName` | Yes | String | 1–120 chars |
| `policyType` | Yes | Enum | `ADVANCED_STUDY` \| `RETAKE` \| `MAX_CREDITS_PER_SEMESTER` \| `MIN_CREDITS_PER_SEMESTER` \| `COURSE_REPEAT_LIMIT` \| `GPA_WARNING` \| `ACADEMIC_PROBATION` \| `OTHER` |
| `condition` | Yes | JSON Object | Valid non-empty JSON object (`{ ... }`, not array/null) |
| `restriction` | No | JSON Object | Optional JSON object |
| `priority` | No | Integer | `0..1000` |
| `grade` | No | Number | `0..1000` (optional/nullable) |
| `description` | No | String | Max 2,000 chars |
| `status` | No | Enum | `DRAFT` \| `ACTIVE` \| `INACTIVE` |
| `approvalRequired` / `isActive` | No | Boolean | Optional |

---

## 7. AI Configuration (`ai_configurations`)

| Field | Required | Type / Format | Constraints |
|---|---|---|---|
| `name` | Yes | String | 2–100 chars |
| `provider` | Yes | Enum | `GEMINI` \| `OTHER` |
| `modelName` | Yes | String | 1–100 chars (Gemini models match `gemini-[a-zA-Z0-9.-]+`) |
| `purpose` | Yes | Enum | `CHAT` \| `EMBEDDING` \| `OCR` |
| `temperature` | No | Number | `0..2` |
| `maxTokens` | No | Integer | `64..32768` |
| `retrievalTopK` | No | Integer | `1..20` |
| `similarityThreshold` | No | Number | `0..1` (nullable) |
| `timeoutSeconds` | No | Integer | `5..120` |
| `dailyRequestLimit` | No | Integer | `1..1,000,000` (nullable) |
| `systemPrompt` | No | String | Max 8,000 chars |
| `fallbackMessage` | No | String | Max 2,000 chars |
| `apiKey` (secret) | Yes | String | 8–500 chars |

---

## 8. Advising & Appointments

| Entity / Field | Required | Constraints |
|---|---|---|
| **Advising Request** — `title` | Yes | 5–255 chars |
| **Advising Request** — `description` | Yes | 10–10,000 chars |
| **Advising Reply** — `content` | Yes | 1–10,000 chars |
| **Advisor Availability** — `dayOfWeek` | Yes | Integer `1..7` |
| **Advisor Availability** — `startTime`, `endTime` | Yes | Non-blank time strings |
| **Appointment Booking** — `startTime`, `reason` | Yes | Non-blank |

---

## 9. Student Study & Learning Plans

| Entity / Field | Required | Constraints |
|---|---|---|
| **Study Plan** — `semesterId`, `courseIds` | Yes | Non-null `semesterId`, non-empty `courseIds` |
| **Learning Task** — `title` | Yes | 1–255 chars |
| **Learning Task** — `description` | No | Max 10,000 chars |
| **Learning Task** — `dueDate` | No | Valid calendar date `YYYY-MM-DD` |
| **Learning Task** — `resourceUrl` | No | Max 1,000 chars, valid `http://` or `https://` URL with domain dot |

---

## 10. Excel Import Rules

- **File format**: `.xlsx` (Courses also accepts `.xls` on BE).
- **Courses import**:
  - Required columns: `Course code`, `Course name`, `Credits`, `Category`.
  - Optional columns: `Status` (`ACTIVE`/`INACTIVE`, default `ACTIVE`), `Material link`, `Prerequisites` (comma/semicolon-separated codes; cycle check enforced).
  - No duplicate course codes within file or against DB.
- **Majors / Cohorts / Combined import (`structureImport.ts` & `AdminStructureImportService`)**:
  - Supports 4 auto-detected modes: `major_only`, `cohort_only`, `major_cohort`, `major_cohort_curriculum`.
  - `Majors` tab rejects files containing `Course code` (must be uploaded in `Cohorts` tab).
  - Existing Majors & Cohorts are reused (upsert); Courses in `major_cohort_curriculum` must already exist and be `ACTIVE` in the course pool.
  - `Is current` accepts `YES`/`NO`/`TRUE`/`FALSE`/`1`/`0`; cannot be `YES` if `Cohort status = INACTIVE`.
  - `Term` must be an integer `0..9`; non-prep credits per cohort must not exceed major `totalCredits`.

---

## 11. System — Database Reset (`/api/admin/database/reset`)

- Restricted to role `ADMIN`.
- Requires request body `{ "confirmation": "RESET" }` (case-insensitive).
- Wipes all operational tables in a single transaction while preserving **only** the signed-in admin account (`users`, `admin_account`, `refresh_tokens` for current admin) plus `roles` and `course_categories`.
