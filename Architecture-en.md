# Architecture (EN)

> Layered Next.js 15 App Router architecture with a single sanctioned data-access point — the `DataDb` port. Server components by default; client islands only where interaction is needed.

## 1. Layers, top-down

| # | Layer | Path | Rules |
|---|---|---|---|
| 1 | Screens | `src/app/(cabinet)/**` | Server components (RSC); `loading.tsx` skeletons; GET reads via facades only |
| 2 | Server Actions | `src/server/actions/**` | All mutations; each starts with `requireDataCtx()/requireStaff()`; mutations are **owner-scoped** by `ctx.studentId` |
| 3 | Domain facades | `src/server/data/<module>.ts` | Business rules, view types, denial audit, status-machine transitions |
| 4 | **Port** | `src/server/data/port.ts` | The `DataDb` interface — the only data contract. Pages/actions import from `@/server/data` ONLY (ESLint `no-restricted-imports`) |
| 5 | Adapters | `memory-db.ts` · Prisma | In-memory deterministic seed (prototype domain) · Prisma (auth/users/sessions) |
| 6 | Seed | `demo-seed.ts` | Fictional data; idempotent Prisma seed — `prisma/seed.ts` (wipe & rebuild) |

**IDOR rule:** every mutation is owner-scoped by `ctx.studentId`; «foreign» and «not found» return the **same unified 404** (no existence oracle); denials are written to `AuditLog` (`OWNERSHIP_DENIED` / `OUTSIDE_FACULTY` / `ROLE_MISMATCH` / `NOT_FOUND`).

## 2. Authentication & security

Sign-in flow: **per-IP rate limit** (30 attempts / 15 min, sliding window) → **account lock** after 5 failures → **argon2** verification (constant-cost, dummy hash for unknown logins) → session issued (random 32 bytes; only SHA-256 stored).

Cookies:
- `__Host-session` — HttpOnly, Secure, SameSite=Lax; the session token.
- `__Host-role` — HMAC-signed cheap role hint for the middleware. Without `AUTH_SECRET` the hint cannot be verified → **fail-closed** (everyone treated as a student; staff gets 403).

Middleware (`src/middleware.ts`): unauthenticated → `/login?next=…`; students on `/staff*` → HTTP 403; mutations — same-origin Origin check (CSRF). Public paths — an allow-list (`/`, `/login`, `/api/health`, `/verify/…`).

Real role checks are **server-side**: `requireUser / requireStaff / requireDataCtx` on every page and every action.

## 3. Canonical status machine (DIG-30)

`RequestStatus` — 10 states:

```
SUBMITTED → ACCEPTED → IN_PROGRESS → READY → ISSUED
     ↘ NEEDS_FIX ↗  ↘ NEEDS_REVISION ↗
REJECTED · CANCELLED · COMPLETED — terminal
```

- Transitions go only through `lib/request-machine`; every step writes a history event (author, reason).
- Staff matrix — `lib/staff-transitions.ts`: terminal states cannot be replayed; «needs rework / reject» require a reason ≥ 5 chars.
- **Canonicalization lesson:** the legacy 5-state dictionary was migrated to the 10-state canon (`COMPLETED→ISSUED`, `NEEDS_REVISION→NEEDS_FIX`); all transition maps, labels and PDF conditions follow the canon (`canPdf → ISSUED|COMPLETED`).

## 4. Roles

| Role | Cabinet | Demo access |
|---|---|---|
| STUDENT | All 23 routes | `anna.smirnova` / `anna-demo-2026` · `ilya.petrov` / `ilya-demo-2026` |
| STAFF | `/staff`: faculty request queue (SLA), request card, tickets chat, announcements, summary | `dean.kovaleva` / `dean-demo-2026` |
| Guest | Landing, `/login`, `/verify/<code>`, `/api/health` | — |

## 5. i18n (RU/EN)

- Dictionaries: `src/lib/i18n/{ru,en}.ts` — flat keys; parity enforced by the type `Record<keyof RuDictionary, string>` and a unit test.
- `t(locale, key, vars)`, `sectionTitle(locale, href)` for page titles.
- Locale — cookie `du-locale`; set via server action `setLocale` (owner-scoped, `revalidatePath('/', 'layout')`, works without JS).
- RU\|EN switch — a segment in the Shell header.
- **Existing RU strings are byte-for-byte frozen** (tests); demo content (names, courses) stays Russian — the interface is translated, not the data.

## 6. AI features

- **Assistant screen** `/ai-assistant` (DIG-46): action cards, chat with session history; offline demo fallback.
- **Floating FAB assistant** (DIG-72): bottom-right corner, coral palette; server action → OpenRouter chat-completions (key only from `process.env.OPENROUTER_API_KEY`); **RAG** — top-3 chunks from the guide (`/guide`) + FAQ (lexical scoring); rate limit 10 questions/min per session; graceful fallback to a guide chunk on API errors.
- **AI guide** (DIG-62): route hints across screens. **Grade dynamics AI** (DIG-66): interactive chart with per-work breakdown — fully offline.
- **Voice** (DIG-65): Web Speech API — dictation and schedule read-aloud; `voiceAssistant` setting flag.
- **MCP server** (DIG-64): personal token (SHA-256 in DB) — grades/schedule/requests exposed to external LLM assistants via Model Context Protocol.

## 7. Micro-animations (DIG-71)

Tokens `--du-fast/base/slow` + `--ease-out`; utilities `.animate-shimmer`, `.animate-bell`, `.press-scale`, `.du-accordion-body`; stagger via `riseDelayStyle(index)` (`src/lib/motion.ts`, 40 ms step). Only `transform`/`opacity`; everything inside `prefers-reduced-motion: no-preference`; transitions ≤ 400 ms.
