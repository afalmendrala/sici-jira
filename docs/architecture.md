# Architecture & System Design

This document is the **canonical contract** for the platform. Every feature spec in
[`docs/specs/`](./specs), the frontend, and the backend reference the data model, API
conventions, and terminology defined here. When something here conflicts with a feature
spec, this document wins.

Product name: **Flowboard** — a Jira-style work-management platform.

---

## 1. High-level architecture

```
┌──────────────────────────────────────────────────────────────┐
│                         Browser (SPA)                          │
│  Next.js 14 App Router · React 18 · TypeScript · Tailwind CSS  │
│  TanStack Query (server state) · dnd-kit (drag & drop)         │
└───────────────────────────────┬────────────────────────────────┘
                                 │  HTTPS / JSON  (REST /api/v1)
┌───────────────────────────────▼────────────────────────────────┐
│                       Spring Boot 3.3 (Java 21)                  │
│  Web MVC · Spring Data JPA · Bean Validation · Spring Security   │
│  Flyway migrations · springdoc-openapi · Scheduler (automation)  │
└───────────────────────────────┬────────────────────────────────┘
                                 │  JDBC
┌───────────────────────────────▼────────────────────────────────┐
│         PostgreSQL 16 (prod)   ·   H2 in-memory (dev/test)       │
└──────────────────────────────────────────────────────────────┘
```

- **Frontend** is a Next.js App-Router application. Server Components fetch read-only data;
  Client Components handle interactivity (drag & drop, forms, filters). Server state is
  owned by TanStack Query; there is no global client store beyond UI ephemeral state.
- **Backend** is a modular monolith. Each domain (project, issue, board, …) is its own
  package with `controller → service → repository → entity` layers plus DTOs.
- **Database** is accessed only through Spring Data JPA repositories. Schema is owned by
  Flyway migrations (`backend/src/main/resources/db/migration`). H2 is used for local dev
  and tests with the same migrations.

---

## 2. Domain model

All entities share a `Long id` primary key (auto-increment), plus `createdAt` / `updatedAt`
audit timestamps (`Instant`). Diagram of the core relationships:

```
User ──reports──┐
                 ▼
Project 1───* Board 1───* BoardColumn
   │             │
   │             └──* Sprint (Scrum only)
   │
   ├──* Issue *──1 Status *──1 Workflow *──* WorkflowTransition
   │      │
   │      ├──* Comment
   │      ├──* IssueLink (Dependency) ──▶ Issue
   │      └──1 Issue (parent: Epic▸Story▸Sub-task)
   │
   ├──* AutomationRule ──* AutomationAction
   ├──* Form ──* FormField ,  Form 1──* FormSubmission
   └──1 ProjectTemplate
```

### 2.1 Entity reference

| Entity | Key fields | Notes |
|---|---|---|
| **User** | `name`, `email`, `avatarColor`, `role` | `role ∈ {ADMIN, MEMBER, VIEWER}` |
| **Project** | `key`, `name`, `description`, `type`, `leadId`, `templateId` | `key` is 2–10 uppercase chars, unique (e.g. `FLOW`). `type ∈ {SCRUM, KANBAN}` |
| **Board** | `projectId`, `name`, `type` | One default board per project; more allowed |
| **BoardColumn** | `boardId`, `name`, `orderIndex`, `wipLimit`, `statusId` | Each column maps to exactly one workflow `Status` |
| **Sprint** | `boardId`, `name`, `goal`, `startDate`, `endDate`, `state` | Scrum only. `state ∈ {FUTURE, ACTIVE, CLOSED}` |
| **Issue** | `key`, `projectId`, `type`, `summary`, `description`, `statusId`, `priority`, `assigneeId`, `reporterId`, `storyPoints`, `sprintId`, `parentId`, `startDate`, `dueDate`, `rank`, `labels` | `key` = `<PROJECT.key>-<seq>` (e.g. `FLOW-42`). `type ∈ {EPIC, STORY, TASK, BUG, SUBTASK}`. `priority ∈ {HIGHEST, HIGH, MEDIUM, LOW, LOWEST}`. `rank` is a lexicographic string for stable ordering |
| **Status** | `name`, `category`, `workflowId` | `category ∈ {TODO, IN_PROGRESS, DONE}` — drives board columns & reporting |
| **Workflow** | `name`, `projectId` | A set of statuses + allowed transitions |
| **WorkflowTransition** | `workflowId`, `name`, `fromStatusId`, `toStatusId`, `requiresApproval`, `approverRole` | `fromStatusId = null` means "from any status" |
| **IssueLink** (Dependency) | `sourceIssueId`, `targetIssueId`, `type` | `type ∈ {BLOCKS, BLOCKED_BY, RELATES_TO, DUPLICATES, DEPENDS_ON}`. Stored once; inverse is derived |
| **Comment** | `issueId`, `authorId`, `body` | |
| **Dashboard** | `name`, `ownerId`, `layout` | `layout` = ordered gadget grid (JSON) |
| **Gadget** | `dashboardId`, `type`, `config`, `x`, `y`, `w`, `h` | `type ∈ {SPRINT_BURNDOWN, VELOCITY, STATUS_PIE, PRIORITY_BAR, ASSIGNED_TO_ME, RECENT_ACTIVITY, CREATED_VS_RESOLVED}` |
| **AutomationRule** | `projectId`, `name`, `enabled`, `trigger`, `conditionsJson` | `trigger ∈ {ISSUE_CREATED, ISSUE_UPDATED, ISSUE_TRANSITIONED, FIELD_CHANGED, SCHEDULED, DUE_DATE_APPROACHING}` |
| **AutomationAction** | `ruleId`, `type`, `paramsJson`, `orderIndex` | `type ∈ {ASSIGN, TRANSITION, ADD_COMMENT, SET_FIELD, SEND_NOTIFICATION, CREATE_SUBTASK, LINK_ISSUE}` |
| **Form** | `projectId`, `name`, `description`, `targetIssueType` | Submissions convert into issues of `targetIssueType` |
| **FormField** | `formId`, `label`, `type`, `required`, `orderIndex`, `optionsJson`, `mappedIssueField` | `type ∈ {TEXT, TEXTAREA, SELECT, MULTISELECT, NUMBER, DATE, USER, CHECKBOX}` |
| **FormSubmission** | `formId`, `dataJson`, `createdIssueId`, `submittedBy` | Immutable record of the raw submission |
| **ProjectTemplate** | `name`, `description`, `projectType`, `configJson` | Prebuilt issue types, workflow, board columns, sample automations |

### 2.2 Enumerations (shared vocabulary)

These enum names are used **verbatim** in the DB, the API JSON, and the TypeScript types.

```
ProjectType      = SCRUM | KANBAN
IssueType        = EPIC | STORY | TASK | BUG | SUBTASK
Priority         = HIGHEST | HIGH | MEDIUM | LOW | LOWEST
StatusCategory   = TODO | IN_PROGRESS | DONE
SprintState      = FUTURE | ACTIVE | CLOSED
LinkType         = BLOCKS | BLOCKED_BY | RELATES_TO | DUPLICATES | DEPENDS_ON
UserRole         = ADMIN | MEMBER | VIEWER
GadgetType       = SPRINT_BURNDOWN | VELOCITY | STATUS_PIE | PRIORITY_BAR
                 | ASSIGNED_TO_ME | RECENT_ACTIVITY | CREATED_VS_RESOLVED
AutomationTrigger= ISSUE_CREATED | ISSUE_UPDATED | ISSUE_TRANSITIONED
                 | FIELD_CHANGED | SCHEDULED | DUE_DATE_APPROACHING
ActionType       = ASSIGN | TRANSITION | ADD_COMMENT | SET_FIELD
                 | SEND_NOTIFICATION | CREATE_SUBTASK | LINK_ISSUE
FormFieldType    = TEXT | TEXTAREA | SELECT | MULTISELECT | NUMBER | DATE | USER | CHECKBOX
```

---

## 3. REST API conventions

- Base path: **`/api/v1`**. All payloads are JSON (`application/json`).
- Resource naming is plural and kebab-free (`/issues`, `/board-columns`). Nested reads use
  query params, not deep paths: `GET /api/v1/issues?projectId=1&sprintId=3&status=TODO`.
- **Verbs:** `GET` (read), `POST` (create), `PUT` (full update), `PATCH` (partial update),
  `DELETE` (remove). Issue status changes go through `POST /issues/{id}/transitions`.
- **Pagination:** `?page=0&size=50&sort=rank,asc`. List responses return a `Page<T>`
  envelope: `{ content, totalElements, totalPages, number, size }`.
- **Errors:** RFC-7807 `application/problem+json`:
  `{ "type", "title", "status", "detail", "instance", "errors": [{field, message}] }`.
- **Timestamps:** ISO-8601 UTC (`2026-07-08T14:22:00Z`). Dates without time: `2026-07-08`.
- **IDs in URLs** are numeric `id`; issue lookups also accept the business `key`
  (`GET /api/v1/issues/FLOW-42`).

### 3.1 Endpoint map (by feature)

| Feature | Representative endpoints |
|---|---|
| Boards | `GET /boards/{id}`, `GET /boards/{id}/columns`, `POST /issues/{id}/rank` (reorder/move) |
| Sprints | `GET /sprints?boardId=`, `POST /sprints`, `POST /sprints/{id}/start`, `POST /sprints/{id}/complete` |
| Timeline | `GET /timeline?projectId=&from=&to=` (issues with start/due + links) |
| Calendar | `GET /calendar?projectId=&month=` (issues bucketed by due date) |
| Dashboards | `GET /dashboards`, `POST /dashboards`, `GET /dashboards/{id}/gadgets/{gid}/data` |
| Tasks | `GET/POST /issues`, `PATCH /issues/{id}`, `POST /issues/{id}/transitions`, `/comments` |
| Automation | `GET/POST /automation-rules`, `POST /automation-rules/{id}/enable`, `.../test` |
| Workflows | `GET/POST /workflows`, `GET /workflows/{id}/transitions` |
| Forms | `GET/POST /forms`, `GET /forms/{id}`, `POST /forms/{id}/submissions` |
| Dependencies | `GET /issues/{id}/links`, `POST /issue-links`, `DELETE /issue-links/{id}` |
| Templates | `GET /templates`, `POST /projects` (accepts `templateId`) |

---

## 4. Cross-cutting concerns

- **Validation** — Bean Validation (`@NotNull`, `@Size`, `@Pattern`) on request DTOs;
  frontend mirrors with zod schemas in `lib/validation`.
- **Mapping** — Entities never leave the service layer. Controllers speak DTOs only;
  mapping lives in `*Mapper` classes.
- **Ranking** — Board/backlog order uses LexoRank-style string ranks so a single item can be
  re-ranked without renumbering siblings. See [`specs/boards.md`](./specs/boards.md).
- **Auth** — Spring Security with a stubbed `X-User-Id` header in dev; JWT-ready. Every write
  records the acting user for audit + automation attribution.
- **OpenAPI** — springdoc serves `/v3/api-docs` and Swagger UI at `/swagger-ui.html`.

---

## 5. Environments

| | Frontend | Backend | DB |
|---|---|---|---|
| **dev** | `next dev` @ :3000 | `mvn spring-boot:run` @ :8080 | H2 in-mem (seeded) |
| **test** | Playwright @ :3000 | JUnit5 + MockMvc | H2 in-mem |
| **prod** | `next build && next start` | fat JAR | PostgreSQL 16 |

The frontend reads the API base URL from `NEXT_PUBLIC_API_BASE_URL` (default
`http://localhost:8080/api/v1`). The backend enables CORS for the frontend origin.

See [`CLAUDE.md`](../CLAUDE.md) for the full stack rationale and commands.
