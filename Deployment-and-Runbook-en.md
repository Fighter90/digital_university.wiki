# Deployment & Runbook (EN)

## The stand

| Parameter | Value |
|---|---|
| Domain | https://ostrovok.store (Caddy, auto-TLS) |
| Server | Timeweb Cloud VM (Ubuntu, Docker 29 + Compose 2.40) — the address and keys are NOT published here: export `DIG_SERVER_HOST` / `DIG_SERVER_USER` / `DIG_DEPLOY_KEY` |
| Directory | `/opt/digital-university` |
| Containers | app (Next.js standalone, health `/api/health`) · db (PostgreSQL 16, 127.0.0.1 only) · caddy · tools (profile: pnpm for migrations/seed) |

## Server secrets (`/opt/digital-university/.env`, chmod 600)

> The server address and keys are not published in the repository.

- `DATABASE_URL=postgresql://university:<db-password>@db:5432/university` — Postgres is not exposed to the outside (docker network / 127.0.0.1 only).
- `AUTH_SECRET` — HMAC role hint. **Without it staff gets 403 (fail-closed)!** Found by the production regression, recorded here.
- `OPENROUTER_API_KEY` — the floating AI assistant (RAG over the guide).

## Deployment procedure (manual)

```bash
git worktree add /tmp/deploy origin/main
rsync -az --delete --exclude .git --exclude node_modules --exclude .next \
  --exclude .env --exclude .task-board --exclude test-results \
  --exclude playwright-report ./ "$DIG_SERVER_USER@$DIG_SERVER_HOST:/opt/digital-university/" \
  -e "ssh -i ~/.ssh/dig_deploy -o IdentitiesOnly=yes"
ssh … "cd /opt/digital-university && docker compose -f deploy/docker-compose.yml build app"
ssh … "… up -d --force-recreate app"
ssh … "… --profile tools run --rm tools sh -c 'pnpm exec prisma migrate deploy'"
curl https://ostrovok.store/api/health   # {"ok":true,"authStore":"prisma"}
```

`--exclude .env` is **mandatory**: server secrets must not be overwritten.

## Demo data seed

Idempotent wipe & rebuild (safe at any moment; recreates fictional data and the jury demo passwords):

```bash
ssh … "cd /opt/digital-university && docker compose … --profile tools run --rm tools \
  sh -c 'echo \"DATABASE_URL=\$DATABASE_URL\" > /app/.env && pnpm db:seed'"
```

The Prisma config reads the `.env` **file**, not an environment variable — hence `echo … > /app/.env` inside the container.

## Production regression

```bash
PLAYWRIGHT_BASE_URL=https://ostrovok.store npx playwright test \
  e2e/prod-crawl.spec.ts e2e/prod-auth.spec.ts --project=desktop-1440
```

Crawler report: `test-results/dig-60-crawl-report-<project>.json` (138 surfaces: 200 + banner + console + network + links).

## Known incidents (and their fixes)

1. **AUTH_SECRET missing from the server .env** → staff 403 (fail-closed) — caught by the regression; fix: add the secret, `up --force-recreate`.
2. **grades TZ flake** (midnight MSK: «Nov 20↔21» UTC/MSK) — the fixture is deterministic now (2099-10-20).
3. **build-lock** — serialized builds; parallel agents must not break distDir.
4. **Double SideNav** (a DIG-48 merge artifact) — glued into one call; sticky header on all widths (the bell panel is no longer overlapped by the hero on mobile).
5. **canPdf/certificates COMPLETED→ISSUED** — DIG-30 status canonicalization in staff-PDF.
6. **2G swap** — watch memory during parallel agent builds (orchestrator OOM kills were the reason for the single-instance lock).
