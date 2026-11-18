# Screens map (EN)

## Student (RU by default, EN via the header switch)

| Route | Screen | Highlights |
|---|---|---|
| `/dashboard` | Home | «Your week» hero, quick actions, widgets (order from settings, DIG-44) |
| `/schedule` | Schedule | Day/Week/Month, Google-Calendar-like drag-scroll; lesson details panel (?event=); ICS |
| `/tasks` | Tasks | Manual tasks + course deadlines, counter badge (DIG-34) |
| `/grades` | Performance | Summary (GPA/credits/rating), gradebook, discipline, session, AI dynamics (DIG-66) |
| `/requests` | Requests & certificates | 3-step wizard, canonical statuses (10), PDF + /verify, 24h repeat window |
| `/deanery` | Deanery tickets | List + manager chat, TS- numbers |
| `/feedback` | Feedback | Type/recipient/anonymous, own requests list |
| `/notifications` | Notifications | Hub + bell panel, quiet hours, channels |
| `/news` | News | Feed + article page, «Read» (DIG-36) |
| `/people` | Directory | «My teachers», cards /people/[id], «Upcoming classes» (staff) |
| `/events` | Events | Poster feed, filters, sign-up/cancel, «N seats left» |
| `/msp` | МСП | Startup catalog, «▲» voting, comments, launch of the day, «Launch a project» |
| `/dpo` | Additional education | Catalog/My programs (progress)/Documents, format+price+duration filters |
| `/finance` | Finance | Summary (study form, stipend, debts), contracts, payments, documents |
| `/help` | FAQ | Categories, search, «not found» → deanery/AI |
| `/guide` | Guide | «How to use the portal»: TOC, search, callouts |
| `/ai-assistant` | AI assistant | Action cards, chat; + floating FAB popup with RAG (OpenRouter, offline fallback) |
| `/profile` `/settings` `/more` | Profile / Settings / More | Security, notifications, widgets, MCP token, theme |
| `/services` | Services catalog | Cards with href (favorites) |
| `/verify/[code]` | Certificate verification | Public (guest), QR code |
| `/api/health` | Health | `{"ok":true,"authStore":"prisma"}` |

## Staff (dean.kovaleva)

| Route | Screen | Highlights |
|---|---|---|
| `/staff` | Summary | Requests today, average response time, overdue |
| `/staff/requests` | Queue | Statuses, SLA highlighting, type/deadline filters |
| `/staff/requests/[number]` | Request card | Student data, allowed transitions, rework reason, certificate PDF |
| `/staff/appeals` (+`[id]`) | Tickets | Chat with reply templates, «Resolved» |
| `/staff/announcements` | Announcements | Preview, publish to the faculty |

Contracts: a student on `/staff*` → 403; unknown/foreign number → unified 404; staff see only their faculty (denial audit).

## Guest

`/` landing · `/login` (+forgot-password) · `/verify/<code>` · `/api/health`.
