# FAAPS Documentation

Project documentation for FAAPS, kept apart from the code repositories.

## Repositories

| Repository | Contents |
| --- | --- |
| [faaps-be](https://github.com/chauducthn/faaps-be) | Spring Boot backend |
| [faaps-fe](https://github.com/chauducthn/faaps-fe) | React frontend |
| [faaps-ext](https://github.com/chauducthn/faaps-ext) | Browser extensions (FAP transcript export, FLM export) |
| faaps-doc (this repository) | Documentation |

## Environment and Setup

- [ENVIRONMENT_SETUP.md](ENVIRONMENT_SETUP.md) — shared AWS environment, frontend local
  development, backend EC2 deployment, and security notes

## Backend (`backend/`)

| Document | Contents |
| --- | --- |
| [ADMIN_API.md](backend/ADMIN_API.md) | Admin API endpoints |
| [RDS_TEAM_SETUP.md](backend/RDS_TEAM_SETUP.md) | Shared development database and Google OAuth setup |
| [advisor-assignment-api.md](backend/advisor-assignment-api.md) | Advisor assignment API contract and database migrations |
| [advisor-assignment-ui-handoff.md](backend/advisor-assignment-ui-handoff.md) | Advisor assignment UI handoff notes |
| [ADMIN_REVIEW_CHANGES.md](backend/ADMIN_REVIEW_CHANGES.md) | Admin review migration notes (historical) |
| [APPOINTMENT_TIME_TESTING.md](backend/APPOINTMENT_TIME_TESTING.md) | Appointment time gates and how to test them locally without waiting |

## Frontend (`frontend/`)

| Document | Contents |
| --- | --- |
| [UI_RULES.md](frontend/UI_RULES.md) | UI design rules. The copy inside `faaps-fe` is the one agents read. |
| [api-endpoint-notes.md](frontend/api-endpoint-notes.md) | API endpoint reference, grouped by controller |
| [database-schema.dbml](frontend/database-schema.dbml) | Database schema for ERD generation |

## Project (`project/`)

| Document | Contents |
| --- | --- |
| [DATA_CONSTRAINTS_README.md](project/DATA_CONSTRAINTS_README.md) | Field constraints across the system |
| [REGEX_README.md](project/REGEX_README.md) | Validation patterns |

## Assets (`assets/`)

Screenshots of the app (`faaps.png`, `faaps-sidebar.png`).
