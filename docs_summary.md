# Chatwoot Documentation Summary

**Source:** context7 (`/chatwoot/docs`, `/websites/developers_chatwoot`) + repo `.env.example` + `docker-compose.production.yaml`

---

## Overview

Chatwoot is an open-source, self-hosted customer support platform offering omnichannel communication (email, social, chat), AI-powered assistance, and a help center portal.

- **Stack:** Ruby on Rails (backend) + Vue.js (frontend)
- **License:** MIT / EE hybrid (core is open-source)
- **Repo:** https://github.com/chatwoot/chatwoot

---

## Installation Methods

### 1. Docker (Recommended for production)

```bash
# Download config files
wget -O .env https://raw.githubusercontent.com/chatwoot/chatwoot/develop/.env.example
wget -O docker-compose.yaml https://raw.githubusercontent.com/chatwoot/chatwoot/develop/docker-compose.production.yaml

# Edit environment variables
nano .env

# Prepare database and start services
docker compose run --rm rails bundle exec rails db:chatwoot_prepare
docker compose up -d
```

### 2. Docker (Development)

```bash
git clone https://github.com/chatwoot/chatwoot
cd chatwoot
cp .env.example .env
# Edit .env with Redis and Postgres credentials
nano .env
nano docker-compose.yaml  # match postgres password

docker compose up
docker compose exec rails bundle exec rails db:chatwoot_prepare
```

### 3. Native / Local Development

**Prerequisites:**
- Ruby (version specified in `.ruby-version`)
- Node.js + pnpm
- PostgreSQL
- Redis
- rbenv (for Ruby version management)

```bash
bundle install && pnpm install
bundle exec rails db:chatwoot_prepare
pnpm dev
# or
overmind start -f ./Procfile.dev
```

Seed test data:
```bash
bundle exec rails db:seed
# For search/performance testing:
bundle exec rails search:setup_test_data
```

---

## Default Ports

| Service     | Port |
|-------------|------|
| Rails app   | 3000 |
| Production  | 8080 (configurable via `PORT` env var) |

---

## Required Environment Variables

### Core (Required)

```shell
SECRET_KEY_BASE=<long-random-secret>    # Generate with: rails secret
FRONTEND_URL=https://your-domain.com

# Required for MFA/2FA functionality — generate with: rails db:encryption:init
ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY=
ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY=
ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT=
```

### Database

```shell
# Option A: Single URL
DATABASE_URL=postgresql://user:password@localhost:5432/chatwoot_production

# Option B: Individual vars
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DATABASE=chatwoot_production
POSTGRES_USERNAME=admin
POSTGRES_PASSWORD=password
```

### Redis

```shell
REDIS_URL=redis://localhost:6379
```

### Rails Environment

```shell
RAILS_ENV=production
PORT=3000
```

---

## Email / SMTP Configuration

SMTP is required for account activation and notifications.

```shell
SMTP_ADDRESS=
SMTP_PORT=587
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_AUTHENTICATION=plain
SMTP_ENABLE_STARTTLS_AUTO=true
SMTP_DOMAIN=<your-domain>
```

**Supported providers:** SendGrid, Mailgun, Mandrill, Amazon SES, or any SMTP server.

---

## Database Setup

```bash
# Runs migrations + seeds in one step (preferred)
bundle exec rails db:chatwoot_prepare

# Or in Docker:
docker compose exec rails bundle exec rails db:chatwoot_prepare
```

---

## Default Login Credentials (Dev Seed)

Created by `db:chatwoot_prepare` / `db:seed`:

| Role | URL | Email | Password |
|---|---|---|---|
| SuperAdmin | `http://localhost:18000/super_admin/sign_in` | `john@acme.inc` | `Password1!` |
| Agent/User | `http://localhost:18000` | `john@acme.inc` | `Password1!` |

---

## Notable Prerequisites

- **PostgreSQL with pgvector** — production Docker image is `pgvector/pgvector:pg16`; pgvector extension required for AI/vector search features
- **Redis** — required for Action Cable (real-time), Sidekiq job queues, and caching
- **SMTP server** — required for email delivery (account activation, notifications)
- **pnpm** — used for frontend asset management (not npm/yarn)
- **rbenv** — recommended for Ruby version management in native installs

---

## Production Deployment Notes

- Use `docker-compose.production.yaml` for production
- `SECRET_KEY_BASE` must be set before building the production Docker image
- Assets are precompiled during build: `RAILS_ENV=production rails assets:precompile`
- Database preparation hook: `rake db:chatwoot_prepare`
- Sidekiq workers run as a separate process/container for background jobs

---

## Key Files in Repo

| File | Purpose |
|------|---------|
| `.env.example` | Template for all environment variables |
| `docker-compose.yaml` | Development Docker setup |
| `docker-compose.production.yaml` | Production Docker setup |
| `Procfile.dev` | Process definitions for local dev (via overmind) |
| `CLAUDE.md` | AI agent dev instructions |

---

## Services Architecture

| Service    | Role                                           |
|------------|------------------------------------------------|
| Rails      | Application server (API + frontend assets)     |
| Sidekiq    | Background job worker (emails, webhooks, etc.) |
| PostgreSQL | Primary relational database (`pgvector/pgvector:pg16` in production) |
| Redis      | Action Cable (realtime), Sidekiq queues, cache |
| Nginx      | Reverse proxy + SSL termination in production  |

---

## SSL / HTTPS (Production)

- Rails app binds to `localhost:3000` by default — not exposed directly.
- Use **Nginx** as a reverse proxy.
- Obtain TLS certificates via **Let's Encrypt** (`certbot`).

---

## Upgrade Process

```bash
# Update image tag in docker-compose.production.yaml, then:
docker compose pull
docker compose run --rm rails bundle exec rails db:chatwoot_prepare
docker compose up -d
```
