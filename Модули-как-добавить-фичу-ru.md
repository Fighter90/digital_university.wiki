# Модули: как добавить фичу (RU)

> Пошаговое руководство «как расширить кабинет новым экраном-модулем». Эталонные примеры: `/msp` (Product Hunt-каталог), `/dpo` (ДПО), `/events` (мероприятия).

## Чек-лист (13 шагов)

### 1. Задача и спека
- Linear задача (DIG-XX, метка `swarm`) с блоками: «Аналог в аудированном ЛК», «Что делаем», «Состав», «Ограничения», «Definition of Done».
- OpenSpec change-папка `openspec/changes/dig-xx-<slug>/`: proposal (зачем/что/non-goals), tasks (шаги ≤ 2 ч), delta-spec (WHEN/THEN).

### 2. Типы данных
`src/server/data/types.ts` — Row-интерфейсы **в конец файла** (merge-безопасность):
```ts
export interface MspProjectRow {
  id: string; slug: string; title: string; tagline: string;
  description: string; tags: string[]; authorStudentId: string;
  authorName: string; createdAt: Date; letter: string;
}
```

### 3. Порт
`src/server/data/port.ts` — методы в конец owner-scoped секции:
```ts
listMspProjects(): Promise<MspProjectRow[]>;
listMspVotesByStudent(studentId: string): Promise<MspVoteRow[]>;
toggleMspVote(studentId: string, projectId: string): Promise<{ voted: boolean; votes: number } | null>;
appendMspComment(studentId: string, projectId: string, input: {...}): Promise<MspCommentRow | null>;
createMspProject(studentId: string, input: {...}): Promise<MspProjectRow>; // slug генерирует слой
```
Мутации — **только owner-scoped**; слой данных генерирует slug/номер; неизвестный/чужой объект — `null` (единый 404 наверху).

### 4. Memory-адаптер
`src/server/data/memory-db.ts`: `let`-хранилища, поля в `MemorySeed`, реализация (UNIQUE-пары через проверку `some`; идемпотентный toggle).

### 5. Фасад
`src/server/data/<модуль>.ts`: сортировки, фильтры, «Запуск дня» (детерминированный!), View-типы карточек, единый 404, аудит отказов.

### 6. Баррель
`src/server/data/index.ts`: экспорт функций + View-типов.

### 7. Server Actions
`src/server/actions/<модуль>.ts`: `validate` → `requireDataCtx` → фасад → `revalidatePath`. Формы работают **без JavaScript** (нативный form action).

### 8. Экраны
`src/app/(cabinet)/<модуль>/page.tsx` (+ `[slug]/page.tsx`) — серверные, `loading.tsx`-скелетон, `notFound()` на несуществующий slug, `ConceptBanner` на странице.

### 9. Компоненты
`src/components/<модул>/**` — карточки, чипы-фильтры (query-параметры), формы. Стили — токены DIG-13 (`coral-`, `accent-`, `rounded-card/pill`, `shadow-soft`); mobile 360 + desktop 1440.

### 10. Меню
`src/components/shell/nav-items.ts`: `MORE_SECTIONS` += `{ href, label }`; `nav-icons.tsx`: свободная иконка Lucide (Rocket/CalendarHeart/BookMarked). Обновить **пин-тест** `tests/cabinet-shell.test.ts` (список «Ещё»).

### 11. Тесты
- Data-контракты (паттерн `tests/msp-data.test.ts`): toggle-семантика, дубликаты невозможны, сортировки, slug детерминирован.
- Рендер страницы (паттерн `prerenderToNodeStream` из `tests/cabinet-shell.test.ts`).
- i18n: ключи в **обоих** словарях (`ru.ts`, `en.ts`), паритет.

### 12. i18n
RU/EN ключи `<модуль>.*` в обоих словарях; RU-значения существующего UI не трогаются.

### 13. Финал
`openspec validate` → `node scripts/swarm/gates.mjs` (**green**) → PR → squash-merge → Linear Done.

## Правила, которые нельзя нарушать

- **IDOR**: чужое/несуществующее — единый 404/403 без оракула; мутации owner-scoped.
- Доступ к данным — только через `@/server/data`; Prisma напрямую из страниц запрещён.
- Никаких реальных персональных данных и брендов вуза; плашка «Концепт для конкурса».
- Секреты — только `.env`; CSP/rate-limit не ослаблять.
- RU-строки существующего UI — байт-в-байт (тесты).

## Как расширять существующий модуль

- **Новое поле**: `types.ts` → port (если наружу) → memory-db + сид → фасад/экран → тест-контракт.
- **Новый статус**: `RequestStatus` → `request-machine` → `staff-transitions` (лейблы/права) → лейблы UI → тесты обеих карт.
- **Новый язык**: файл словаря + `Locale` + тест паритета; третий сегмент переключателя.
- **Новая AI-фича**: офлайн-демо логика обязательна; внешние вызовы — server action + env-ключ + rate-limit + graceful fallback.
