# QA Regression (EN)

## «Roles × languages» matrix

| | RU | EN |
|---|---|---|
| **Student** (anna.smirnova) | full functionality: 23 routes, mutations | EN interface, RU demo content |
| **Staff** (dean.kovaleva) | /staff: queue/card/tickets/announcements | EN Shell + titles |
| **Guest** | landing, /login, /verify | EN landing strings |

Playwright commands:
```bash
PLAYWRIGHT_BASE_URL=https://ostrovok.store npx playwright test --project=desktop-1440
PLAYWRIGHT_BASE_URL=https://ostrovok.store npx playwright test --project=mobile-360
# crawler:
PLAYWRIGHT_BASE_URL=https://ostrovok.store npx playwright test e2e/prod-crawl.spec.ts
```

## What to verify per role

**Student:** login → /dashboard; schedule (day/week, lesson details); requests (wizard, canonical statuses, PDF); tickets (chat); feedback; tasks; grades (summary/gradebook/discipline/session/AI dynamics); news; directory; events (sign-up/cancel); МСП (vote/un-vote/comment); ДПО (tabs/filters/enroll); finance; FAQ; guide (search); AI assistant (FAB → question); settings (notifications/widgets/password/MCP token); logout.

**Staff:** login → /staff; queue (SLA); request card (transitions, rework reason, certificate PDF); tickets (templates, «Resolved»); announcements; a student gets 403 on /staff*.

**Guest:** landing CTA; wrong credentials → an error; /verify of an unknown code → an honest 404 page.

## Languages (EN)

- The RU\|EN switch in the header → Shell, 20 section titles, request statuses, forms, empty states — in English.
- `document.documentElement.lang` = `en`.
- Reload — the locale persists (cookie `du-locale`).
- Demo content stays RU (by design).

## Deterministic checks (no eyeballing)

- `/api/health` = `{"ok":true,"authStore":"prisma"}`.
- Crawler: 138 surfaces, 0 answers ≥ 400 (except intentional 404/307), console clean, a banner on every page.
- Report: `test-results/dig-60-crawl-report-<project>.json`.

## Known regression pitfalls

1. **Login rate limit** (30/15 min per IP) — wait out the window after a series of runs.
2. **grades TZ flake** — fixed with a deterministic fixture (2099-10-20); do not reintroduce.
3. **Parallel builds** — .next-build.lock; never run two worktree builds at once.
4. Playwright browsers: after a Playwright update — `npx playwright install chromium`.
