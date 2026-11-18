# Деплой и Runbook (RU)

## Стенд

| Параметр | Значение |
|---|---|
| Домен | https://ostrovok.store (Caddy, авто-TLS) |
| Сервер | Timeweb Cloud VM (Ubuntu, Docker 29 + Compose 2.40) — адрес и ключ НЕ публикуются: экспортируйте `DIG_SERVER_HOST` / `DIG_SERVER_USER` / `DIG_DEPLOY_KEY` |
| Каталог | `/opt/digital-university` |
| Контейнеры | app (Next.js standalone, health `/api/health`) · db (PostgreSQL 16, только 127.0.0.1) · caddy · tools (профиль: pnpm для миграций/сида) |

## Секреты сервера (`/opt/digital-university/.env`, chmod 600)

> Адрес сервера и ключи не публикуются в репозитории.

- `DATABASE_URL=postgresql://university:<db-password>@db:5432/university` — Postgres не проброшен наружу (только docker-сеть/127.0.0.1).
- `AUTH_SECRET` — HMAC role-hint. **Без него staff получает 403 (fail-closed)!** Найдено регрессом, зафиксировано здесь.
- `OPENROUTER_API_KEY` — плавающий AI-ассистент (RAG по справке).

## Процедура деплоя (ручная)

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

`--exclude .env` **обязателен**: серверные секреты не перетираются.

## Сид демо-данных

Идемпотентный wipe & rebuild (безопасен в любой момент; пересоздаёт вымышленные данные и демо-пароли жюри):

```bash
ssh … "cd /opt/digital-university && docker compose … --profile tools run --rm tools \
  sh -c 'echo \"DATABASE_URL=\$DATABASE_URL\" > /app/.env && pnpm db:seed'"
```

Prisma-конфиг читает `.env` **файл**, не переменную окружения — поэтому `echo … > /app/.env` внутри контейнера.

## Регресс прода

```bash
PLAYWRIGHT_BASE_URL=https://ostrovok.store npx playwright test \
  e2e/prod-crawl.spec.ts e2e/prod-auth.spec.ts --project=desktop-1440
```

Отчёт краулера: `test-results/dig-60-crawl-report-<project>.json` (138 поверхностей: 200 + плашка + консоль + сеть + ссылки).

## Известные инциденты (и как закрыты)

1. **AUTH_SECRET отсутствовал в серверном .env** → staff 403 (fail-closed) — найдено регрессом; фикс: добавить секрет, `up --force-recreate`.
2. **TZ-флейк grades-теста** (полночь МСК: «20↔21 ноября» UTC/МСК) — фикстура детерминирована (2099-10-20).
3. **build-lock** — serialized build; параллельные агенты обязаны не ломать distDir.
4. **Двойной SideNav** (артефакт merge DIG-48) — склеен в один вызов; sticky-хэдэр на всех ширинах (панель колокольчика не перекрывается hero на mobile).
5. **canPdf/certificates COMPLETED→ISSUED** — канонизация статусов DIG-30 в staff-PDF.
6. **Swap 2G** — при параллельных сборках агентов следить за памятью (OOM-убийства оркестратора — причина появления single-instance lock).
