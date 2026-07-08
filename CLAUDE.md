# CLAUDE.md — Flowboard

Guidance for Claude Code (and humans) working in this repository. **Flowboard** is a
Jira-style work-management platform: boards, timelines, calendars, dashboards, automation,
workflows, forms, and dependencies.

---

## Repository layout

```
/                       ← project root
├── CLAUDE.md           ← you are here (master technical spec)
├── README.md           ← quick start
├── frontend/           ← Next.js 14 + Tailwind UI (Playwright e2e)
├── backend/            ← Spring Boot 3.3 API (JUnit 5 tests)
└── docs/               ← technical specifications
    ├── architecture.md ← CANONICAL data model + API contract (read first)
    └── specs/          ← one .md per feature
```

When you change behavior, update the matching spec in `docs/specs/` in the same change.
`docs/architecture.md` is the source of truth for the domain model and API shape — keep the
backend entities, the frontend TypeScript types, and that document in sync.

---

## Technology stack

### Frontend (`/frontend`)
| Concern | Choice |
|---|---|
| Framework | **Next.js 14** (App Router, React 18, TypeScript) |
| Styling | **Tailwind CSS 3** + CSS variables for theming |
| Server state | **TanStack Query v5** |
| Drag & drop | **@dnd-kit** (boards, backlog, timeline) |
| Charts | lightweight SVG components in `components/charts` |
| Forms/validation | **react-hook-form** + **zod** |
| E2E testing | **Playwright** (`frontend/e2e`) |
| Unit testing | Vitest + Testing Library |

### Backend (`/backend`)
| Concern | Choice |
|---|---|
| Framework | **Spring Boot 3.3**, **Java 21** |
| Web | Spring Web MVC (REST) |
| Persistence | Spring Data JPA + Hibernate |
| Migrations | **Flyway** |
| Database | **H2** (dev/test) · **PostgreSQL 16** (prod) |
| Validation | Jakarta Bean Validation |
| API docs | springdoc-openapi (Swagger UI) |
| Security | Spring Security (dev header auth, JWT-ready) |
| Testing | **JUnit 5** + Mockito + Spring MockMvc + Testcontainers (optional) |
| Build | Maven |

---

## Feature set

Each feature is specified in `docs/specs/<feature>.md`.

| Feature | Spec | Summary |
|---|---|---|
| **Boards** | [boards.md](docs/specs/boards.md) | Scrum & Kanban boards; drag-drop, WIP limits, backlog, sprints |
| **Timeline** | [timeline.md](docs/specs/timeline.md) | Gantt-style scheduling, dependency lines, project monitoring |
| **Calendar** | [calendar.md](docs/specs/calendar.md) | Due dates across week/month; drag to reschedule |
| **Dashboards** | [dashboards.md](docs/specs/dashboards.md) | Customizable gadget grid; burndown, velocity, pies |
| **Task Management** | [task-management.md](docs/specs/task-management.md) | Issue CRUD, assignment, sub-tasks, comments, search |
| **Automation** | [automation.md](docs/specs/automation.md) | No-code trigger→condition→action rules |
| **Workflows** | [workflows.md](docs/specs/workflows.md) | Configurable statuses, transitions, approvals |
| **Forms** | [forms.md](docs/specs/forms.md) | Standardized intake; submissions become issues |
| **Dependencies** | [dependencies.md](docs/specs/dependencies.md) | Issue links, blockers, scheduling relationships |
| **Project Templates** | [project-templates.md](docs/specs/project-templates.md) | Prebuilt project/workflow structures |

---

## Common commands

### Backend
```bash
cd backend
mvn spring-boot:run            # start API on :8080 (H2, auto-seeded)
mvn test                       # run JUnit 5 test suite
mvn -q clean verify            # full build + tests
# Swagger UI: http://localhost:8080/swagger-ui.html
```

### Frontend
```bash
cd frontend
npm install                    # install dependencies (Node 18+ required)
npm run dev                    # start UI on :3000
npm run build                  # production build
npm run test:e2e               # Playwright end-to-end tests
npm run lint                   # ESLint
```

> Node/npm is not required to work on the backend. The frontend expects the backend running
> at `NEXT_PUBLIC_API_BASE_URL` (default `http://localhost:8080/api/v1`). Without it, the UI
> falls back to in-repo mock fixtures so pages still render.

---

## Conventions

- **Domain vocabulary** is fixed in `docs/architecture.md §2.2`. Do not invent new status
  categories, issue types, or enum spellings — reuse the shared ones on both sides of the wire.
- **Backend packages** are by domain: `com.standardinsurance.jira.<feature>` with
  `controller / service / repository / entity / dto / mapper` inside.
- **API** follows `docs/architecture.md §3` (paths, pagination, RFC-7807 errors).
- **Frontend routes** mirror features: `/boards`, `/timeline`, `/calendar`, `/dashboards`,
  `/backlog`, `/forms`, `/settings/automation`, `/settings/workflows`.
- **Tests** ship with features: a controller has a `@WebMvcTest`, a service has a unit test,
  a UI view has a Playwright spec.
- Keep new code consistent with the file it lives in (naming, comment density, idioms).

---

## Definition of done for a feature

1. Backend: entity + migration + repository + service + controller + DTOs + mapper.
2. Backend tests: service unit test + controller `@WebMvcTest` (+ one integration test).
3. Frontend: route/page + components + typed API client in `lib/api`.
4. Frontend test: at least one Playwright spec covering the happy path.
5. Docs: `docs/specs/<feature>.md` updated; `docs/architecture.md` updated if the model changed.
