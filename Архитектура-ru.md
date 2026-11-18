# Архитектура (RU)

> Слоистая архитектура Next.js 15 App Router с единственной санкционированной точкой доступа к данным — «портом» `DataDb`. Серверные компоненты по умолчанию; клиентские острова — только там, где нужен интерактив.

## 1. Слои сверху вниз

| # | Слой | Путь | Правила |
|---|---|---|---|
| 1 | Экраны | `src/app/(cabinet)/**` | Серверные компоненты (RSC); `loading.tsx`-скелетоны; GET-чтение только через фасады |
| 2 | Server Actions | `src/server/actions/**` | Все мутации; вход через `requireDataCtx()/requireStaff()`; мутации **owner-scoped** по `ctx.studentId` |
| 3 | Фасады домена | `src/server/data/<модуль>.ts` | Бизнес-правила, View-типы, аудит отказов, машинные переходы |
| 4 | **Порт** | `src/server/data/port.ts` | Интерфейс `DataDb` — единственный контракт. Страницы/actions импортируют ТОЛЬКО из `@/server/data` (ESLint `no-restricted-imports`) |
| 5 | Адаптеры | `memory-db.ts` · Prisma | In-memory детерминированный сид (домен прототипа) · Prisma (auth/пользователи/сессии) |
| 6 | Сид | `demo-seed.ts` | Вымышленные данные; идемпотентный Prisma-сид — `prisma/seed.ts` (wipe & rebuild) |

**Правило IDOR:** любая мутация owner-scoped по `ctx.studentId`; «чужое» и «несуществующее» дают **единый 404** (нет оракула существования); отказы пишутся в `AuditLog` (`OWNERSHIP_DENIED` / `OUTSIDE_FACULTY` / `ROLE_MISMATCH` / `NOT_FOUND`).

## 2. Аутентификация и безопасность

Поток входа: **per-IP rate limit** (30 попыток / 15 мин, скользящее окно) → **account lock** после 5 неудач → **argon2** верификация (constant-cost, dummy-хэш для неизвестных логинов) → выпуск сессии (random 32 байта; в БД только SHA-256).

Куки:
- `__Host-session` — HttpOnly, Secure, SameSite=Lax; токен сессии.
- `__Host-role` — HMAC-подписанный «дешёвый» хинт роли для middleware. Без `AUTH_SECRET` верификация невозможна → **fail-closed** (все считаются студентами, staff получает 403).

Middleware (`src/middleware.ts`): незалогиненных → `/login?next=…`; студентов на `/staff*` → HTTP 403; мутации — same-origin Origin-проверка (CSRF). Открытые пути — белый список (`/`, `/login`, `/api/health`, `/verify/…`).

Реальные проверки роли — **серверно**: `requireUser / requireStaff / requireDataCtx` на каждой странице и в каждом action.

## 3. Каноническая машина статусов (DIG-30)

`RequestStatus` — 10 статусов:

```
SUBMITTED → ACCEPTED → IN_PROGRESS → READY → ISSUED
     ↘ NEEDS_FIX ↗  ↘ NEEDS_REVISION ↗
REJECTED · CANCELLED · COMPLETED — терминальные
```

- Переходы — только через `lib/request-machine`; каждый шаг пишет событие истории (автор, причина).
- Матрица сотрудника — `lib/staff-transitions.ts`: терминальные не переигрываются; «Нужна доработка/Отклонить» требуют причину ≥ 5 символов.
- **Урок канонизации:** старый 5-статусный словарь мигрирован на 10-статусный (`COMPLETED→ISSUED`, `NEEDS_REVISION→NEEDS_FIX`); все карты переходов, лейблы и PDF-условия приведены к канону (`canPdf → ISSUED|COMPLETED`).

## 4. Роли

| Роль | Кабинет | Демо-доступ |
|---|---|---|
| STUDENT | Все 23 маршрута | `anna.smirnova` / `anna-demo-2026` · `ilya.petrov` / `ilya-demo-2026` |
| STAFF | `/staff`: очередь заявок (SLA), карточка заявки, обращения, объявления, сводка | `dean.kovaleva` / `dean-demo-2026` |
| Гость | Лендинг, `/login`, `/verify/<код>`, `/api/health` | — |

## 5. i18n (RU/EN)

- Словари: `src/lib/i18n/{ru,en}.ts` — плоские ключи; паритет закреплён типом `Record<keyof RuDictionary, string>` и юнит-тестом.
- `t(locale, key, vars)`, `sectionTitle(locale, href)` для заголовков страниц.
- Локаль — cookie `du-locale`; установка — server action `setLocale` (owner-scoped, `revalidatePath('/', 'layout')`, работает без JS).
- Переключатель RU|EN — сегмент в шапке Shell.
- **RU-строки существующего UI байт-в-байт неизменны** (тесты); демо-контент (ФИО, дисциплины) остаётся на русском.

## 6. AI-функции

- **AI-ассистент** `/ai-assistant` (DIG-46): карточки действий, чат; fallback на демо-ответы офлайн.
- **Плавающий FAB-ассистент** (DIG-72): правый нижний угол, coral-палитра; server action → OpenRouter chat-completions (ключ только `process.env.OPENROUTER_API_KEY`); **RAG** — топ-3 чанка справки (`/guide`) + FAQ (lexical scoring); rate-limit 10 вопросов/мин; graceful fallback на чанк справки.
- **AI-гид** (DIG-62): маршрутные подсказки по экранам. **AI-динамика оценок** (DIG-66): интерактивный график с разбором работ — офлайн.
- **Голос** (DIG-65): Web Speech API — диктовка и озвучка расписания; флаг в настройках.
- **MCP-сервер** (DIG-64): персональный токен (SHA-256 в БД) — оценки/расписание/заявки внешним LLM-ассистентам.

## 7. Микро-анимации (DIG-71)

Токены `--du-fast/base/slow` + `--ease-out`; утилиты `.animate-shimmer`, `.animate-bell`, `.press-scale`, `.du-accordion-body`; каскад через `riseDelayStyle(index)` (`src/lib/motion.ts`, шаг 40 мс). Только `transform`/`opacity`; всё внутри `prefers-reduced-motion: no-preference`; переходы ≤ 400 мс.
