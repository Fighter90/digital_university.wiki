# SDD-процесс (RU)

> Spec-Driven Development: **спецификация — единственный источник правды**, код догоняет спеку. Инструмент — OpenSpec (`openspec` CLI) + change-папки в `openspec/changes/<change-id>/`.

## 1. Артефакты

```
openspec/
├── config.yaml          # схема spec-driven + контекст проекта
├── project.md           # контекст для агентов (стек, ограничения)
├── specs/<capability>/  # ТЕКУЩАЯ правда системы (после archive)
└── changes/<change-id>/ # предложение изменений: proposal → tasks → delta
```

## 2. Поток одной задачи

1. Linear задача (DIG-XX, метка `swarm`) берётся роем из Todo.
2. Создаётся change-папка `openspec/changes/dig-xx-<slug>/`:
   - `proposal.md` — зачем, что делаем, **non-goals**;
   - `tasks.md` — чек-лист шагов ≤ 2 ч;
   - `specs/<capability>/spec.md` — delta: **ADDED / MODIFIED / REMOVED**, каждый Requirement с Scenario **WHEN/THEN**.
3. Executor реализует по `tasks.md`, отмечает выполненное; гейты зелёные.
4. Reviewer ACCEPT/RETURN; security PASS/FAIL; documenter пишет changelog.
5. PR squash-merge в main; Linear → Done.
6. Позже — `openspec archive <change>` вливает дельту в `specs/`.

## 3. Правила (нарушение = RETURN)

- **Спека прежде кода** — меняется поведение → сначала delta-спека.
- Каждый Requirement проверяем: Scenario WHEN/THEN.
- Правки `specs/` напрямую запрещены — только через change-папку.
- `openspec validate` обязан проходить.
- Комментарии Linear/changelog/ai-log — на русском; код, идентификаторы, коммиты — на английском.

## 4. Реальный пример (DIG-68 «МСП»)

```
openspec/changes/dig-68-msp-startups/
├── proposal.md      — зачем (нет места показать проект), что делаем,
│                      non-goals (никакой реальной коммерции)
├── tasks.md         — 22 пункта ≤ 2 ч: data-слой → экраны → меню → тесты
└── specs/msp-catalog/spec.md
    ## ADDED Requirements
    ### Requirement: Голосование владельца
    Scenario: студент голосует и снимает голос
      WHEN студент нажимает «▲ Поддержать» второй раз
      THEN голос снимается, счётчик уменьшается, дубль-строки нет
```

Приёмка: 18 data-тестов покрывают каждый Scenario; гейты green; reviewer ACCEPT; security PASS (IDOR — owner-scoped мутации).
