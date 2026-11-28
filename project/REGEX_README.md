# FAAPS Regex Reference

Complete inventory of validation and parsing regular expressions used across `FAAPS-backend`, `FAAPS-frontend`, and `FAAPS-flm-exporter`.

---

## 1. Academic Structure

### 1.1 Course Code
- **Pattern (`CODE_PART`)**:
  ```regex
  (?:[A-Z]{3}\d{2}[\dx][a-z]?\*?|[A-Z][A-Za-z]{1,5}\d{0,2}(?:[_-][A-Za-z0-9.*]+)*(?:\*\.?\d+(?:\.\d+)?)?\*?)
  ```
- **Full Pattern**:
  ```regex
  ^<CODE_PART>(?:/<CODE_PART>)*$
  ```
- **Valid examples**: `CSD201`, `SSL101c`, `PEN`, `PHE_COM*1`, `IoT_GRA_ELE`, `NWC203c/NWC204`
- **Used in**:
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/academic/controller/AdminCourseController.java`
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/academic/service/AdminCourseWriteHelper.java`
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/academic/service/CourseImportValidator.java`
  - `FAAPS-frontend/src/modules/academic/validations/course.schema.ts`
  - `FAAPS-frontend/src/modules/management/utils/importChecks.ts`

### 1.2 Major Code
- **Pattern**:
  ```regex
  ^[A-Z][A-Z0-9]{1,5}$
  ```
- **Rule**: 2–6 uppercase letters/digits starting with an uppercase letter (e.g. `SE`, `AI`, `IA`, `SS`, `DS`, `CS`).
- **Used in**:
  - `FAAPS-frontend/src/modules/management/components/majors/CreateMajorModal.tsx`
  - `FAAPS-frontend/src/modules/management/components/majors/MajorCodeCreator.tsx`
  - `FAAPS-frontend/src/modules/management/utils/structureImport.ts`

### 1.3 Cohort Version
- **Pattern**:
  ```regex
  ^K(0[1-9]|[1-9]\d)$
  ```
- **Rule**: `K` followed by 2 digits from `01` to `99` (e.g. `K18`, `K19`, `K20`, `K21`).
- **Used in**:
  - `FAAPS-frontend/src/modules/academic/validations/curriculum.schema.ts` *(case-insensitive `/i`)*
  - `FAAPS-frontend/src/modules/management/utils/structureImport.ts`

### 1.4 Semester Code
- **Pattern**:
  ```regex
  ^(SP|SU|FA)(\d{4})$
  ```
- **Rule**: Term prefix (`SP` Spring, `SU` Summer, `FA` Fall) + 4-digit year (e.g. `SP2026`, `SU2026`, `FA2026`).
- **Used in**:
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/academic/service/AdminSemesterService.java` *(case-insensitive `(?i)(SP|SU|FA)[0-9]{4}`)*
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/academic/service/AdminStructureImportService.java`
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/user/service/ExpectedGraduation.java`
  - `FAAPS-frontend/src/modules/management/components/curriculum/semesterRangeUtils.ts`
  - `FAAPS-frontend/src/modules/management/utils/structureImport.ts`

### 1.5 Prep / Non-Credit Course Prefix (Excluded from Curriculum Credit Sum / Term 0)
- **Pattern**:
  ```regex
  ^(PHE|VOV|GDQP|OTP|TMI|TPI|PEN|TRS|LUK).*
  ```
- **Rule**: Identifies physical education, military education, orientation, traditional instrument, and English preparation courses.
- **Used in**:
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/academic/service/AdminCurriculumCourseHelper.java`
  - `FAAPS-frontend/src/modules/management/components/curriculum/CohortCurriculumWorkspace.tsx`

### 1.6 Course Material Link (URL)
| Variant | Pattern | Where |
|---|---|---|
| Optional (DTO) | `^$\|^https?://\S+$` | `AdminCourseController.java` |
| Strict non-empty | `^https?://\S+$` | `AdminCourseRowWriter.java` |
| With domain dot | `^https?://\S+\.\S+$` *(case-insensitive)* | `CourseImportValidator.java`, `course.schema.ts`, `importChecks.ts` |
| Scheme check | `^[a-zA-Z][a-zA-Z0-9+.-]*:` | `learningPlan.schema.ts` |

### 1.7 Integer / Year / Term Checks
- **4-digit year**: `^\d{4}$` (`SemesterPickerField.tsx`, `semesterRangeUtils.ts`)
- **Non-negative integer (term / attendance / semester)**: `^\d+$` (`AttendanceFileParser.java`, `importChecks.ts`, `structureImport.ts`)

---

## 2. User, Identity & Authentication

### 2.1 Student Code
| Variant | Pattern | Rule & Examples | Where |
|---|---|---|---|
| Strict (Cohort 01–22) | `^[A-Z]{2}(0[1-9]\|1\d\|2[0-2])\d{4}$` | 2 uppercase letters + cohort `01–22` + 4 digits (e.g. `SE190001`) | `StudentOnboardingService.java`, `StudentCodeValidator.java`, `register.schema.ts`, `accountRules.ts` |
| Generic | `^[A-Z]{2}[0-9]{6}$` | 2 uppercase letters + 6 digits | `IdentityInput.java`, `shared/validation/identity.ts` |

### 2.2 Advisor Code
- **Pattern**:
  ```regex
  ^ADV\d{3}$
  ```
- **Rule**: `ADV` followed by 3 digits (e.g. `ADV001`).
- **Used in**: `FAAPS-frontend/src/modules/management/utils/accountRules.ts`

### 2.3 Email Address
- **Pattern**:
  ```regex
  ^[^\s@]+@[^\s@]+\.[^\s@]+$
  ```
- **Rule**: Standard non-whitespace email with domain and TLD (max 255 chars).
- **Used in**:
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/user/service/UserRoleEmailHelper.java`
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/academic/service/StudentRegistrationService.java`
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/common/validation/IdentityInput.java`

### 2.4 Phone Number
| Variant | Pattern | Rule & Examples | Where |
|---|---|---|---|
| Vietnamese mobile (strict) | `^0[35789]\d{8}$` | 10 digits starting with `03`, `05`, `07`, `08`, `09` (e.g. `0901234567`) | `StudentOnboardingService.java`, `AdminUserInputValidator.java`, `register.schema.ts`, `accountRules.ts` |
| International / flexible | `^(?=(?:\D*\d){8,15}\D*$)\+?[0-9 .()-]{8,20}$` | 8–15 digits allowing `+`, spaces, dots, hyphens, parentheses | `IdentityInput.java`, `shared/validation/identity.ts` |

### 2.5 Password Rules
| Flow | Pattern(s) | Rule | Where |
|---|---|---|---|
| Reset / Auth | `^(?=.*[A-Za-z])(?=.*\d).{8,72}$` | 8–72 chars, at least 1 letter & 1 digit | `PasswordResetSupport.java`, `auth.schema.ts` |
| Student Registration | `[a-z]`, `[A-Z]`, `\d`, `[^A-Za-z0-9]` *(each required, length 8–72)* | Lowercase + uppercase + digit + special char | `StudentRegistrationService.java`, `register.schema.ts` |

### 2.6 Dates
- **ISO Date (`YYYY-MM-DD`)**: `^\d{4}-\d{2}-\d{2}$` (`register.schema.ts`, `learningPlan.schema.ts`, `semesterRangeUtils.ts`)
- **Year-Month (`YYYY-MM`)**: `^\d{4}-\d{2}$` (`shared/lib/months.ts`)

---

## 3. AI, System & Utilities

### 3.1 Gemini Model Identifier
- **Pattern**:
  ```regex
  gemini-[a-zA-Z0-9.-]+
  ```
- **Used in**:
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/ai/service/GeminiGateway.java`
  - `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/ai/service/GeminiVisionClient.java`

### 3.2 Safe SQL Table Name Check (Admin Database Reset)
- **Pattern**:
  ```regex
  ^[A-Za-z0-9_]+$
  ```
- **Used in**: `FAAPS-backend/src/main/java/vn/edu/fpt/faaps/dashboard/service/AdminDatabaseService.java`

### 3.3 CSV Quoting Check
- **Pattern**: `[",\r\n]` (`shared/lib/csv.ts`) and `[",\n]` (`attendance.service.ts`)

---

## 4. Chrome Extension (`FAAPS-flm-exporter/parser.js`)

| Purpose | Pattern |
|---|---|
| Course code token filter (prerequisites) | `^([A-Z]{3}\d{3}[a-z]?\|[A-Z]{2,6}([_-][A-Z0-9]+)*(\*\d+)?)$` |
| 2-letter Major code extraction | `^[A-Z]{2}$` |
| Cohort extraction from FLM code | `_K(\d{2})` / `K(\d{2})` |
| Category inference — `OJT` | `^OJT` |
| Category inference — `CAP` | `490` / `_GRA_` |
| Category inference — `PREP` | `^(OTP\|PEN\|TRS\|VOV\|PHE\|TMI\|GDQP)` |
| Category inference — `GEN` | `^(MLN\|HCM\|VNR\|SSG\|SSL\|JPD\|CHN\|ENW\|EXE)` |
| Category inference — `FOUND` | `^(MAE\|MAD\|MAS\|CSI\|CEA\|OSG\|NWC)` |
| Category inference — `SPEC` | `(_COM\|_ELE)` |
| Empty prerequisite sentinel | `^none$` *(case-insensitive)* |
