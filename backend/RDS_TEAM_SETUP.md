# Shared RDS Setup (Development Only)

The `faaps-dev` database holds the FAAPS schema, including the advisor assignment
migration. The shared application user is `faaps_app`. It can read and change
application data, but it cannot create or alter tables.

Never put the database password, the Google Client Secret, or a credentials JSON
file in Git or in a team chat.

## Contents

1. [One-Time Setup per Developer](#1-one-time-setup-per-developer)
2. [Troubleshooting](#2-troubleshooting)
3. [Google OAuth for Local Development](#3-google-oauth-for-local-development)
4. [Account Provisioning and Authentication](#4-account-provisioning-and-authentication)
5. [Schema Changes](#5-schema-changes)

---

## 1. One-Time Setup per Developer

### Prerequisites

Install Git, Java 21, Maven, and PowerShell 7.

### Step 1: Clone the backend repository

Check out the team branch:

```bash
git clone -b thiencdse173019 https://github.com/chauducthn/faaps-be.git
```

### Step 2: Allow your IP in the RDS security group

Ask the AWS account owner to allow **your current public IP `/32`** for the MySQL
TCP port `3306` in the RDS security group.

Do not open `0.0.0.0/0`. Repeat this step whenever your public IP changes.

### Step 3: Obtain the shared password

Get the `faaps_app` password from the owner through a secure private channel. Do not
use the RDS master password for application development.

### Step 4: Start the application

In the backend directory, run one of the following:

```powershell
./scripts/Start-Rds.ps1
```

Or fill in a private `.env` based on `.env.example` and run:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\Start-FromEnv.ps1
```

The launcher downloads the AWS public CA bundle, builds a local PKCS12 truststore,
and starts Spring Boot with certificate and hostname verification. The CA bundle and
truststore stay under `%LOCALAPPDATA%\FAAPS`, outside Git. Spring Boot does not read
`.env` without the launcher.

### Step 5: Verify the API

Check [http://localhost:8080/api/health](http://localhost:8080/api/health). A healthy
API returns:

```json
{"status":"ok","service":"faaps-api"}
```

Stop the process with Ctrl+C.

---

## 2. Troubleshooting

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The connection times out. | The RDS IP rule or the local firewall. | Confirm that your current `/32` is allowed on port `3306`. |
| Authentication fails. | The shared password. | Re-check the password with the owner. |
| Certificate validation fails. | A stale CA bundle in the truststore. | Delete `%LOCALAPPDATA%\FAAPS\rds-truststore-roots.p12` and rerun the script to rebuild it from the current AWS CA bundle. |

---

## 3. Google OAuth for Local Development

### Step 1: Create the OAuth client

The Google Cloud project owner creates a Google Auth Platform OAuth client of type
**Web application**.

Set the authorized redirect URI exactly to:

```text
http://localhost:8080/login/oauth2/code/google
```

Configure the app audience as **External** for personal Google accounts. While the
app is in the **Testing** status, add each team member's Google account as a test
user.

Request only the identity scopes needed for sign-in: `openid`, `profile`, and
`email`.

### Step 2: Start with Google sign-in enabled

```powershell
./scripts/Start-Rds.ps1 -EnableGoogle
```

The script asks for the OAuth Client ID and Client Secret if they are not already
present in environment variables.

### Step 3: Start the redirect

Open [http://localhost:8080/oauth2/authorization/google](http://localhost:8080/oauth2/authorization/google).

Never place the Client Secret in `.env.example` or in Git.

---

## 4. Account Provisioning and Authentication

### Identity linking

The backend resolves Google identities by `sub` and links an existing account by
verified email.

### Provisioning order

Admins provision Students and Advisors first through `POST /api/admin/users`.

- A Student profile requires a student code, an active curriculum, and an enrollment
  semester.
- An Advisor profile is identified by the associated user email and uses the default
  advisee capacity.
- Advisor assignment setup stores an exact start date in
  `advisors.assignment_start_date`.

A newly registered Google Student without a provisioned profile can still
authenticate. An Admin can then complete the academic profile for that same verified
account.

### Session and refresh tokens

The frontend login flow uses the HttpOnly session cookie and calls `/api/auth/me`.
Refresh tokens are rotated through `POST /api/auth/refresh` using an HttpOnly cookie,
and are persisted as hashes in `refresh_tokens`.

| Cookie property | Default | Note |
| --- | --- | --- |
| `SameSite` | `Lax` | Required for the local HTTP flow. |
| Lifetime | 14 days | |
| `Secure` | Disabled | Enable with `FAAPS_AUTH_COOKIE_SECURE=true` when the app is served exclusively over HTTPS. |

Expired or invalid sessions return HTTP 401. The frontend should call refresh once
and return to the login screen if the refresh also returns 401.

Admin password login already works against RDS.

---

## 5. Schema Changes

Schema changes require a reviewed migration run by the database owner. The shared
account deliberately has no DDL permissions.

The database contains development data, including a bootstrap Admin account. Do not
use the current Admin password in a deployed environment.
