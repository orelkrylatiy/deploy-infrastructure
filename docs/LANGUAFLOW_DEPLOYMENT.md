# LanguaFlow deployment template

This repository now includes example configuration for the TutorFlow codebase as two systemd services managed by deploy-manager:

- `langua-api`: NestJS + Fastify API on loopback port 4000, backed by PostgreSQL.
- `langua-web`: Next.js web application on loopback port 3000. Browser API calls are rewritten by Next to the local API.

Both use artifact delivery and keep their environment files in the deploy-manager shared directory. These files are templates only: replace domains, certificate paths, database credentials and secrets before use.

## 1. Prepare the VPS

Install deploy-manager using [INSTALLATION.md](INSTALLATION.md). Confirm Node.js 22+, npm, PostgreSQL, Nginx and systemd are available. The manager's preflight is read-only.

Copy the project configs:

```bash
sudo install -o root -g deploy -m 640 examples/project-config/langua-api-artifact.toml /etc/deploy-manager/projects/langua-api.toml
sudo install -o root -g deploy -m 640 examples/project-config/langua-web-artifact.toml /etc/deploy-manager/projects/langua-web.toml
sudo -u deploy deploy-manager init langua-api
sudo -u deploy deploy-manager init langua-web
```

The manager creates:

- `/var/www/projects/langua-api/current`
- `/var/www/projects/langua-api/shared/.env`
- `/var/www/projects/langua-web/current`
- `/var/www/projects/langua-web/shared/.env`

Populate the two shared environment files before starting services. The deploy user needs read access. Do not put secrets in GitHub variables, workflow YAML, release artifacts or logs.

## 2. PostgreSQL

Create a dedicated database and role for the school app. Restrict PostgreSQL to localhost unless a separately reviewed network design requires remote access. Use a unique password and a backup schedule.

Example database URL:

```text
DATABASE_URL=postgresql://langua_app:URL_ENCODED_PASSWORD@127.0.0.1:5432/langua_prod
```

Use a URL-encoded password. Before the first application deployment, take a database backup. Example:

```bash
sudo -u postgres pg_dump -Fc langua_prod > /var/backups/langua_prod-before-release.dump
```

Test restore procedures separately. Deploy-manager rollback restores application files only; it does not roll back PostgreSQL migrations.

## 3. API environment

Populate `/var/www/projects/langua-api/shared/.env` with at least:

```dotenv
NODE_ENV=production
PORT=4000
HOST=127.0.0.1
DATABASE_URL=postgresql://langua_app:URL_ENCODED_PASSWORD@127.0.0.1:5432/langua_prod
COOKIE_SECRET=REPLACE_WITH_AT_LEAST_32_RANDOM_BYTES
CORS_ORIGINS=https://school.example.com
TRUST_PROXY=true
OUTBOX_ENABLED=true
OUTBOX_POLL_MS=5000

# Optional AI provider
AI_PROVIDER=glm
AI_FAKE_PROVIDER=false
GLM_API_KEY=

# Optional Telegram integration
TELEGRAM_BOT_TOKEN=
TELEGRAM_BOT_USERNAME=
TELEGRAM_WEBHOOK_SECRET=
TELEGRAM_WEBHOOK_URL=https://api.school.example.com/api/telegram/webhook
APP_PUBLIC_URL=https://api.school.example.com

# Set only for the one-time bootstrap command, then remove all three values.
BOOTSTRAP_ADMIN_EMAIL=
BOOTSTRAP_ADMIN_PASSWORD=
BOOTSTRAP_ADMIN_NAME=
```

Keep `COOKIE_SECRET` private and stable between releases. The Telegram webhook secret must be a random value of at least 32 characters. The bot token is created with Telegram's BotFather. The webhook URL must be publicly reachable over HTTPS.

## 4. Web environment

Populate `/var/www/projects/langua-web/shared/.env`:

```dotenv
NODE_ENV=production
PORT=3000
TUTORFLOW_DATA_SOURCE=api
TUTORFLOW_API_URL=http://127.0.0.1:4000/api
```

The web build must use `TUTORFLOW_DATA_SOURCE=api` and the loopback API URL so Next.js writes the correct rewrite into its production routes manifest. The same values must remain present at runtime.

## 5. Install systemd units

Copy and review the templates:

```bash
sudo install -o root -g root -m 644 examples/systemd/langua-api.service /etc/systemd/system/langua-api.service
sudo install -o root -g root -m 644 examples/systemd/langua-web.service /etc/systemd/system/langua-web.service
sudo systemctl daemon-reload
sudo systemctl enable langua-api.service langua-web.service
```

Grant the deploy user permission to restart/check only these two units using a sudoers drop-in and `visudo`. Do not grant unrestricted sudo. The exact systemctl path can be checked with `command -v systemctl`.

## 6. Nginx and TLS

Copy `examples/nginx/languaflow.conf` into the Nginx sites configuration. Replace `school.example.com` and certificate paths with the actual domain. Obtain TLS certificates, validate with `nginx -t`, and reload Nginx.

Both services bind only to loopback. Expose only Nginx's HTTPS ports publicly. Do not expose PostgreSQL or Node service ports to the Internet.

## 7. GitHub Actions

Copy the TutorFlow deployment workflow to `TutorFlow/.github/workflows/deploy-production.yml` (it is maintained in the TutorFlow repository). Configure these repository secrets:

- `DEPLOY_HOST`
- `DEPLOY_USER` (normally `deploy`)
- `DEPLOY_SSH_KEY`
- `DEPLOY_KNOWN_HOSTS`

Use a verified SSH host fingerprint. The workflow uploads complete runtime artifacts to the manager's incoming directory, runs the API database migration against the shared production environment, deploys API, then deploys web. It is manual-dispatch only and should be protected by GitHub Environment approval.

The deploy user must be able to read both shared environment files and execute only the two configured service restart/check/stop commands through sudo.

## 8. First release

1. Confirm PostgreSQL backup and shared environment files.
2. Run the deployment workflow.
3. Check `deploy-manager status langua-api` and `deploy-manager status langua-web`.
4. Check `curl -fsS http://127.0.0.1:4000/health/ready` and `curl -fsS http://127.0.0.1:3000/api/health`.
5. Bootstrap the initial administrator once from the deployed API release:

```bash
cd /var/www/projects/langua-api/current
npm run db:bootstrap-admin:prod
```

The three `BOOTSTRAP_ADMIN_*` values must be present in the API shared environment file for this command. Remove them immediately after the account is created. Do not use the bootstrap script to reset an existing admin password.

6. Sign in, verify the admin, calendar, subjects, student roster and tutor/student flows.
7. Connect Telegram only after configuring the bot token, username, webhook secret and public webhook URL.

## 9. Backups and rollback

Back up PostgreSQL with `pg_dump` on a schedule and before every migration. Back up `/etc/deploy-manager/projects`, both shared directories, and Nginx/systemd configuration. Store backups outside the VPS.

`deploy-manager rollback langua-api` and `deploy-manager rollback langua-web` roll back code separately. A rollback does not undo database changes, messages already sent, or external effects. Keep migrations additive and backward-compatible.


## Persistent TutorFlow Ops data

The Langua web artifact uses a legacy SQLite database for the private `/ops` finance dashboard. It must survive immutable release switches. The web project config therefore sets:

```toml
shared_dirs = [".data"]
```

Set `TUTORFLOW_OPS_DB_PATH=/var/www/projects/langua-web/shared/.data/tutorflow-ops.sqlite` in the web shared environment file. This keeps the database outside disposable releases.

Before the first deployment with this config, inspect the existing deployment for `.data/tutorflow-ops.sqlite`. If it contains live records, stop or quiesce the web process and use SQLite's backup API (or a consistent offline copy) to place it at the shared path. Do not copy a live WAL database by copying only the main file. Back up the shared database independently; `shared_dirs` is persistence, not backup.

The GitHub deployment artifact excludes `.data/`, so a build-time or local SQLite file cannot overwrite the shared production database.
