# FAAPS Environment Setup Guide

This guide covers the shared AWS environment, local frontend development against the
remote backend, and backend deployment to EC2.

## Contents

1. [Shared AWS Environment](#1-shared-aws-environment)
2. [Accessing the Deployed Web App](#2-accessing-the-deployed-web-app)
3. [Frontend Team: Local Development](#3-frontend-team-local-development)
4. [Backend Team: Deploying to EC2](#4-backend-team-deploying-to-ec2)
5. [Security Notes](#5-security-notes)

---

## 1. Shared AWS Environment

| Component | Address / Notes |
| --- | --- |
| Frontend | [http://56.10.8.193](http://56.10.8.193) |
| API base URL | [http://56.10.8.193/api](http://56.10.8.193/api) |
| Health check | [http://56.10.8.193/api/health](http://56.10.8.193/api/health) |
| Database | AWS RDS. Write operations affect shared data. |

The addresses and service names above are provided by the team. Check the health
endpoint and the EC2 instance status before any demo.

---

## 2. Accessing the Deployed Web App

### Steps

1. Open [http://56.10.8.193](http://56.10.8.193) in a browser. If the page does not
   load, check the EC2 instance and Nginx, or ask the person responsible for
   deployment. No local FE or BE installation is required to use this web app.

2. **Admin** signs in with the single admin account and the password received
   through a private channel. This account is linked in `admin_control`, and the
   system has no admin handover flow: only the current admin can operate.

3. **Student / Advisor** signs in with Google, provided OAuth is configured for the
   deployment address. A newly registered Google student account may not have an
   academic profile or curriculum yet, so the advisor assignment features are not
   fully available for that account.

4. Every create, update, or delete action on this web app writes to the **shared
   AWS RDS instance**. Use only demo data that the team has agreed on, and sign out
   after a test session.

### Reading the health endpoint

Open [http://56.10.8.193/api/health](http://56.10.8.193/api/health).

| Status | Meaning | Action |
| --- | --- | --- |
| `502` | The web app loads but the API is unreachable. | Check the backend service and Nginx. |
| `401` | Not authenticated. | Sign in first. |
| `403` | Missing permission or a CSRF problem. | Check the role and the CSRF token. |
| `500` | Backend error. | Read the backend logs. |

The server currently runs over plain HTTP. Add HTTPS before sharing the deployment
on a public network.

---

## 3. Frontend Team: Local Development

The frontend runs locally while talking to the remote backend on AWS. There is no
need to install or start a backend on the frontend machine.

### Prerequisites

- Node.js and npm
- Network access to `http://56.10.8.193`

### Clone and install

```bash
git clone https://github.com/chauducthn/faaps-fe.git
cd faaps-fe
npm install --legacy-peer-deps
```

Use `--legacy-peer-deps` because it matches the team's current configuration and
avoids peer dependency conflicts.

### Environment file

Create a `.env.local` file at the root of the frontend repository:

```dotenv
VITE_BACKEND_URL=http://56.10.8.193
VITE_API_URL=/api
```

### Run

```bash
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173). Restart Vite after
changing `.env.local`.

### How the proxy works

Vite forwards `/api`, `/oauth2`, and `/ws` to the EC2 instance. The browser keeps
calling `/api` on `localhost:5173`, so the application session cookie and the CSRF
token work on a single origin.

The backend already allows CORS from `http://localhost:5173` and
`http://56.10.8.193`.

### Direct API calls (limited use)

You can set `VITE_API_URL=http://56.10.8.193/api` to call APIs that do not need a
signed-in session directly.

Do not use this approach to test the full sign-in flow. A `SameSite=Lax` cookie is
not sent reliably from a `localhost` page to an API on a different IP over HTTP.
Use the proxy setup above for the admin flow. Google OAuth additionally requires a
matching redirect URI and `FAAPS_FRONTEND_URL`, which CORS alone cannot guarantee.

---

## 4. Backend Team: Deploying to EC2

### Steps

1. Review and test the changes, then push to the deployment branch (`main` or
   `master`).

2. SSH into the EC2 instance using the team account and SSH key.

3. Confirm the repository on EC2 is on the deployment branch, then run:

```bash
cd ~/faaps-be
git pull
mvn clean package -DskipTests
sudo systemctl restart faaps-backend
sudo systemctl status faaps-backend --no-pager
```

### Reading the service log

If the service does not start, read the log:

```bash
sudo journalctl -u faaps-backend.service -n 50 -f
```

### Deployment notes

- Nginx reverse-proxies the `/api` prefix to Spring Boot.
- Use `-DskipTests` only when you need a fast build on EC2. **Run the tests before
  pushing.**
- Before the first deployment, verify the systemd service name, the repository path,
  and the command that starts the JAR.
- For database migrations, follow the separate migration guide and back up RDS
  before restarting the service.
- The server currently runs over HTTP. Add HTTPS before using it outside the test
  environment.

---

## 5. Security Notes

- Never commit the RDS password, the Google OAuth Client Secret, or any `.env`
  file that contains secrets to Git.
- Never share passwords over a public network.
- Avoid delete and update operations on important data in the shared RDS instance.
- The shared development database is documented in
  [RDS_TEAM_SETUP.md](backend/RDS_TEAM_SETUP.md).
