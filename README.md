# Flowboard

A Jira-style work-management platform — boards, timelines, calendars, dashboards,
automation, workflows, forms, and dependency tracking.

> **Frontend:** Next.js 14 + Tailwind CSS (Playwright e2e)
> **Backend:** Spring Boot 3.3 + Java 21 (JUnit 5)
> **Docs:** [`docs/`](./docs) — a technical spec per feature

## Features

- 🗂️ **Boards** — Scrum & Kanban with drag-and-drop, WIP limits, sprints & backlog
- 📅 **Timeline** — Gantt-style scheduling with dependency lines
- 🗓️ **Calendar** — due dates across weeks and months, drag to reschedule
- 📊 **Dashboards** — customizable gadget grid (burndown, velocity, pies)
- ✅ **Task Management** — issues, sub-tasks, assignment, comments, search
- ⚡ **Automation** — no-code trigger → condition → action rules
- 🔀 **Workflows** — configurable statuses, transitions & approvals
- 📝 **Forms** — standardized intake that converts into work items
- 🔗 **Dependencies** — issue links & blockers with scheduling impact
- 🧩 **Project Templates** — prebuilt project & workflow structures

## Quick start

```bash
# 1) Backend  (Java 21 + Maven)
cd backend && mvn spring-boot:run          # → http://localhost:8080  (H2, auto-seeded)

# 2) Frontend (Node 18+)
cd frontend && npm install && npm run dev  # → http://localhost:3000
```

- API docs (Swagger UI): http://localhost:8080/swagger-ui.html
- Backend tests: `cd backend && mvn test`
- Frontend e2e: `cd frontend && npm run test:e2e`

## Documentation

Start with [`docs/architecture.md`](./docs/architecture.md) — the canonical data model and
API contract — then browse per-feature specs in [`docs/specs/`](./docs/specs). Repo-wide
engineering guidance lives in [`CLAUDE.md`](./CLAUDE.md).

## Project structure

```
frontend/   Next.js app (App Router), Tailwind, Playwright
backend/    Spring Boot modular monolith, Flyway, JUnit 5
docs/       architecture.md + specs/<feature>.md
```
