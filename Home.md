# 🏠 Цифровой деканат — Wiki

> **Двуязычная вики проекта.** Русский — основные страницы; English — полный зеркальный набор.
> **Bilingual wiki.** Russian pages are canonical; English mirrors are complete.

**Прод / Live:** https://ostrovok.store · **Репозиторий / Repo:** [Fighter90/digital_university](https://github.com/Fighter90/digital_university)

---

## 🇷🇺 Русский

| Страница | О чём |
|---|---|
| [Архитектура (RU)](Архитектура-ru) | Слои Next.js 15, порт данных DataDb, owner-scope, fail-closed middleware, канон статусов DIG-30, i18n, AI-функции |
| [Рой агентов (RU)](Рой-агентов-ru) | Supervisor → orchestrator → executor → gates → reviewer → security → documenter; промпт-контракты, rate-limit, сальвадж-процедура |
| [SDD-процесс (RU)](SDD-процесс-ru) | OpenSpec: change-папки, proposal/tasks/delta-spec, архивация, правила |
| [Работа с LLM (RU)](Работа-с-LLM-ru) | GLM-5.3-flash через OpenCode: промпт-контракт executor'а, DEV_SUMMARY, лимиты 5h, параллельные агенты |
| [Модули: как добавить фичу (RU)](Модули-как-добавить-фичу-ru) | 13-шаговый чек-лист нового экрана по эталону /msp, правила IDOR/i18n |
| [Деплой и Runbook (RU)](Деплой-и-Runbook-ru) | rsync → build → up → migrate → health; секреты сервера; сид; регресс прода |
| [Карта экранов (RU)](Карта-экранов-ru) | Все маршруты студента и сотрудника |
| [Регресс QA (RU)](Регресс-QA-ru) | Матрица «роли × языки», Playwright-команды, чек-лист дефектов |

## 🇬🇧 English

| Page | About |
|---|---|
| [Architecture (EN)](Architecture-en) | Next.js 15 layers, DataDb port, owner-scope, fail-closed middleware, canonical status machine (DIG-30), i18n, AI features |
| [Agent Swarm (EN)](Agent-Swarm-en) | Supervisor → orchestrator → executor → gates → reviewer → security → documenter; prompt contracts, rate limits, salvage procedure |
| [SDD Process (EN)](SDD-Process-en) | OpenSpec: change folders, proposal/tasks/delta-spec, archiving, rules |
| [LLM Workflow (EN)](LLM-Workflow-en) | GLM-5.3-flash via OpenCode: executor prompt contract, DEV_SUMMARY, 5h limits, parallel agents |
| [Modules: adding a feature (EN)](Modules-adding-a-feature-en) | 13-step checklist for a new screen using /msp as the reference |
| [Deployment & Runbook (EN)](Deployment-and-Runbook-en) | rsync → build → up → migrate → health; server secrets; demo seed; production regression |
| [Screens map (EN)](Screens-map-en) | All student and staff routes |
| [QA Regression (EN)](QA-Regression-en) | «Roles × languages» matrix, Playwright commands, defect checklist |

---

## 📚 Руководства / Guides

| RU | EN |
|---|---|
| [Руководство пользователя](https://github.com/Fighter90/digital_university/blob/main/docs/user-guide-ru.md) | [User guide](https://github.com/Fighter90/digital_university/blob/main/docs/user-guide-en.md) |
| [Руководство администратора](https://github.com/Fighter90/digital_university/blob/main/docs/admin-guide-ru.md) | [Administrator guide](https://github.com/Fighter90/digital_university/blob/main/docs/admin-guide-en.md) |
| [Сопроводительная документация](https://github.com/Fighter90/digital_university/blob/main/docs/accompanying-docs-ru.md) | [Accompanying docs](https://github.com/Fighter90/digital_university/blob/main/docs/accompanying-docs-en.md) |

## Быстрые факты / Quick facts

| | |
|---|---|
| Стек / Stack | Next.js 15 (App Router, RSC), React 19, TypeScript, Tailwind, Prisma + PostgreSQL |
| Тесты / Tests | Vitest 1900+ unit · Playwright 38 e2e-спеков × 2 профиля (desktop 1440 / mobile 360) |
| Роль STUDENT | `anna.smirnova` / `anna-demo-2026` · `ilya.petrov` / `ilya-demo-2026` |
| Роль STAFF | `dean.kovaleva` / `dean-demo-2026` → кабинет `/staff` |
| Агенты роя / Swarm model | GLM-5.3-flash (Z.AI) через / via OpenCode CLI |
| Лицензия контента | Все данные вымышленные · All data is fictional (концепт для конкурса / hackathon concept) |
EOF
cd /tmp/dig-wiki && mv /tmp/dig-wiki/Home.md /tmp/dig-wiki/Home.md.bak 2>/dev/null; mv Home.md.bak Home.md 2>/dev/null; echo "Home.md written"; head -3 Home.md