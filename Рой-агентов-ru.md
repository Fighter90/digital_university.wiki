# Рой агентов (RU)

> Автоматизированный конвейер разработки поверх OpenCode CLI и модели **GLM-5.3-flash** (Z.AI). Оркестратор берёт задачи Linear (метка `swarm`, статус Todo), создаёт ветку и прогоняет задачу через конвейер агентов до squash-PR в main.

## 1. Состав и роли

| Агент | Файл/процесс | Роль |
|---|---|---|
| **supervisor** | `scripts/swarm/supervisor.sh` | Бесконечный цикл: запуск оркестратора `--max 1 --rounds 3`, рестарт через 60 с после падений, выход при «queue empty». Single-instance lock, переживает SIGKILL. |
| **orchestrator** | `scripts/swarm/orchestrator.mjs` | Выбор задачи → ветка `pochtasergeia/dig-XX-…` от `origin/main` → раунды executor → gates → reviewer → security → documenter → push + PR → auto-merge. Подробный лог каждого шага. |
| **executor** | GLM-воркер (OpenCode) | Реализует задачу по описанию Linear + замечаниям ревью. Таймаут 30 мин; при `code=null` (rate-limit) — cooldown 180 с, до 2 повторов; после раундов «commits on branch: N; blocked → using done» — гейты по готовым коммитам. |
| **reviewer** | fresh context | Ревью диффа по чек-листу SDD/IDOR/edge-cases. Вердикт **ACCEPT** или **RETURN** со списком пунктов → скармливается executor'у следующего раунда. |
| **security** | fresh context | IDOR/owner-scope, секреты, CSRF, аудит отказов. **PASS/FAIL**; FAIL блокирует merge. |
| **documenter** | fresh context | `CHLOG_FIXED` / `CHLOG_NOTES` / `STORY` → Linear-комментарий + `docs/ai-log/`. |

## 2. Гейты качества

`scripts/swarm/gates.mjs`: `npm run lint` → `tsc --noEmit` → `next build` (под `.next-build.lock`, serialized) → `vitest run`. Критерий — `GATES_SUMMARY: green`. Красные гейты возвращаются executor'у с полным выводом.

## 3. Настройка (как это было поднято)

1. OpenCode CLI + провайдер Z.AI (GLM-5.3-flash); агент executor определяется промптом в `orchestrator.mjs`.
2. Supervisor в фоне: `nohup bash scripts/swarm/supervisor.sh > /tmp/swarm-supervisor-dig.log 2>&1 &`. Лог шагов — `/tmp/swarm-orch-digital-university.log` (tee).
3. Linear-проект связан меткой `swarm`: Todo = очередь, In Progress = взято, Done = закрыто. Статусы меняет только оркестратор; спорные — человек.
4. Страх-коммиты WIP каждые ~10 минут — машина может уснуть, executor'ы гибнут по таймауту.
5. Rate-limit GLM (5-часовое окно) — главный источник `code=null`: cooldown 180 с, политика «до 2 повторов», затем «commits on branch → using done» (гейты по ветке без нового кода).

## 4. Цикл «RETURN → доработка» (реальный пример DIG-37)

Round 1 — executor собрал «Справочник», гейты green → reviewer **RETURN** по 2 пунктам («Ближайшие пары только у преподавателей», «точный набор Моих преподавателей»). Round 2 — executor закрыл пункты («раунд 5»), гейты green → reviewer **ACCEPT** → security **PASS** (IDOR невозможен — белый список каталога) → documenter → PR #50 → merge. Итог: 8 коммитов, 3 раунда, 5 запусков executor'а с учётом rate-limit таймаутов.

## 5. Сальвадж-процедура (осиротевшие ветки)

Когда executor осиротел (машина уснула / лимит), а main ушёл вперёд:

1. Сохранить незакоммиченные файлы ветки (wip-коммит `wip: … salvage`).
2. `git merge origin/main` внутрь ветки.
3. **Union-резолв** конфликтов: обе стороны конфликта + дедупликация импорт-блоков и словарей; точечный ремонт склеек вида `})),  getO` / `});  it(`.
4. `tsc` → gates до **green**.
5. `git push -f` ветки (GitHub пересчитывает DIRTY→CLEAN) → merge PR.

За одну сессию применено к DIG-37, 38, 41, 42, 43, 48 (у DIG-48 — 47 файлов, +4868 строк).

## 6. Параллельные агенты

Финальный спринт: 3 конвейера одновременно — основной рой (DIG-41) + изолированные worktree-агенты (DIG-69 EN-локализация, DIG-70 справка; затем DIG-43, DIG-42). Изоляция: отдельный worktree + ветка + запрет портов 3000–3010 и `.next-build.lock`; агент создаёт PR, **merge делает оператор** (сальвадж + гейты).

## 7. Команды

```bash
node scripts/swarm/orchestrator.mjs --max 1        # одна задача
node scripts/swarm/orchestrator.mjs --dry-run      # показать очередь
nohup bash scripts/swarm/supervisor.sh > /tmp/swarm-supervisor-dig.log 2>&1 &
```
