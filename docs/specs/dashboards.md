# Dashboards

## 1. Overview

Dashboards give a project or team an at-a-glance, customizable view of progress: burndown
trends, velocity history, status/priority breakdowns, personal work queues, and recent
activity. A dashboard is a named grid of **gadgets** — small, self-contained reporting
widgets — that a user arranges, resizes, and configures without writing code. Dashboards are
owned by a user but can be shared read-only with a project or the whole workspace, making them
the primary reporting surface referenced from `/dashboards` in the navigation.

Dashboards are read-only aggregations: they never mutate issues, sprints, or workflow state.
Every gadget's numbers are computed on read from the same underlying data boards, sprints, and
issues already expose (see [boards.md](./boards.md), [task-management.md](./task-management.md)).

## 2. User stories

- As a **team member**, I want a personal dashboard with an "Assigned to me" gadget so I can
  see my open work without navigating to the board and filtering manually.
- As a **Scrum Master**, I want a sprint burndown gadget on my dashboard so I can track
  whether the active sprint is on pace without opening the board each time.
- As a **project lead**, I want a velocity gadget showing the last several sprints so I can
  set realistic commitments for the next sprint planning session.
- As a **stakeholder**, I want a status pie and a priority bar gadget so I can understand at a
  glance how work is distributed across the backlog.
- As a **dashboard owner**, I want to share my dashboard with my project so teammates see the
  same view without each rebuilding it.
- As a **user**, I want to rearrange and resize gadgets by dragging so I can prioritize the
  metrics I care about most.
- As a **manager**, I want a "Created vs. Resolved" gadget so I can see whether the team is
  keeping up with incoming work over time.
- As a **new team member**, I want a "Recent activity" gadget so I can catch up on what changed
  on the project since I last looked.

## 3. Domain model

Dashboards own two entities defined in [`architecture.md §2.1`](../architecture.md#21-entity-reference):
`Dashboard` and `Gadget`. Both inherit the standard `id`, `createdAt`, `updatedAt` audit fields
described in `architecture.md §2`.

### 3.1 `Dashboard`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `name` | `String` | Required, 1–120 chars |
| `ownerId` | `Long` | FK → `User`. Only the owner can edit layout/gadgets |
| `layout` | `JSON` | Ordered gadget grid; derived from the `Gadget` rows below (denormalized cache for fast reads) |
| `visibility` | `String` | `PRIVATE \| PROJECT \| WORKSPACE` — see [Business rules](#5-business-rules) |
| `projectId` | `Long`, nullable | Required when `visibility = PROJECT`; scopes sharing to one project |
| `isDefault` | `boolean` | At most one default dashboard per user; shown on login |
| `createdAt` / `updatedAt` | `Instant` | Standard audit fields |

### 3.2 `Gadget`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `dashboardId` | `Long` | FK → `Dashboard` |
| `type` | `GadgetType` | `SPRINT_BURNDOWN \| VELOCITY \| STATUS_PIE \| PRIORITY_BAR \| ASSIGNED_TO_ME \| RECENT_ACTIVITY \| CREATED_VS_RESOLVED` (exact spelling per `architecture.md §2.2`) |
| `config` | `JSON` | Type-specific parameters — see [§3.3](#33-gadget-config-by-type) |
| `x`, `y` | `int` | Grid cell position (0-indexed), 12-column grid |
| `w`, `h` | `int` | Grid cell span. Minimum `w=2`, `h=2` |
| `title` | `String`, nullable | Optional override of the gadget's default title |
| `createdAt` / `updatedAt` | `Instant` | Standard audit fields |

### 3.3 Gadget `config` by type

Each gadget type reads a different subset of `config`. All are optional except where noted;
omitted fields fall back to dashboard-level defaults (current project/sprint context).

| Type | `config` shape | Computed metric |
|---|---|---|
| `SPRINT_BURNDOWN` | `{ "sprintId": 42 }` (required — no "current sprint" magic; the gadget is pinned to one sprint) | Remaining story points per day vs. the ideal guideline line |
| `VELOCITY` | `{ "boardId": 7, "sprintCount": 5 }` | Committed vs. completed story points per sprint, last N sprints |
| `STATUS_PIE` | `{ "projectId": 3, "sprintId": null }` | Issue count grouped by `Status.category` (or raw `Status.name`, toggle `groupBy`) |
| `PRIORITY_BAR` | `{ "projectId": 3, "statusCategory": null }` | Issue count grouped by `Priority`, optionally filtered to a status category |
| `ASSIGNED_TO_ME` | `{ "projectId": null, "statusCategories": ["TODO", "IN_PROGRESS"] }` | List of issues where `assigneeId = <current user>` |
| `RECENT_ACTIVITY` | `{ "projectId": 3, "limit": 15 }` | Latest issue creates/updates/transitions/comments, newest first |
| `CREATED_VS_RESOLVED` | `{ "projectId": 3, "periodDays": 30, "bucket": "DAY" }` | Two time series: issues created vs. issues moved to a `DONE`-category status, bucketed by day/week |

## 4. API

All endpoints are under `/api/v1` per [`architecture.md §3`](../architecture.md#3-rest-api-conventions).
List endpoints return the standard `Page<T>` envelope.

### 4.1 List dashboards visible to the current user

```http
GET /api/v1/dashboards?page=0&size=20
```

```json
{
  "content": [
    {
      "id": 11,
      "name": "Sprint Health",
      "ownerId": 4,
      "visibility": "PROJECT",
      "projectId": 3,
      "isDefault": true,
      "gadgetCount": 5,
      "createdAt": "2026-06-01T09:00:00Z",
      "updatedAt": "2026-07-07T16:12:00Z"
    }
  ],
  "totalElements": 3,
  "totalPages": 1,
  "number": 0,
  "size": 20
}
```

### 4.2 Create a dashboard

```http
POST /api/v1/dashboards
Content-Type: application/json

{
  "name": "Sprint Health",
  "visibility": "PROJECT",
  "projectId": 3
}
```

`201 Created`, `Location: /api/v1/dashboards/11`, body is the created dashboard (no gadgets yet).

### 4.3 Get a dashboard with its gadgets

```http
GET /api/v1/dashboards/11
```

```json
{
  "id": 11,
  "name": "Sprint Health",
  "ownerId": 4,
  "visibility": "PROJECT",
  "projectId": 3,
  "isDefault": true,
  "gadgets": [
    {
      "id": 101,
      "type": "SPRINT_BURNDOWN",
      "title": null,
      "config": { "sprintId": 42 },
      "x": 0, "y": 0, "w": 6, "h": 4
    },
    {
      "id": 102,
      "type": "STATUS_PIE",
      "title": "Backlog health",
      "config": { "projectId": 3 },
      "x": 6, "y": 0, "w": 3, "h": 4
    }
  ],
  "createdAt": "2026-06-01T09:00:00Z",
  "updatedAt": "2026-07-07T16:12:00Z"
}
```

### 4.4 Add a gadget

```http
POST /api/v1/dashboards/11/gadgets
Content-Type: application/json

{
  "type": "VELOCITY",
  "config": { "boardId": 7, "sprintCount": 5 },
  "x": 0, "y": 4, "w": 6, "h": 4
}
```

`201 Created`, body is the created `Gadget`.

**Error — invalid type:**

```json
{
  "type": "https://flowboard.dev/errors/validation",
  "title": "Constraint Violation",
  "status": 400,
  "detail": "Gadget type 'PIE_CHART' is not a recognized GadgetType",
  "instance": "/api/v1/dashboards/11/gadgets",
  "errors": [
    { "field": "type", "message": "must be one of SPRINT_BURNDOWN, VELOCITY, STATUS_PIE, PRIORITY_BAR, ASSIGNED_TO_ME, RECENT_ACTIVITY, CREATED_VS_RESOLVED" }
  ]
}
```

### 4.5 Move/resize a gadget (layout update)

```http
PATCH /api/v1/dashboards/11/gadgets/101
Content-Type: application/json

{ "x": 0, "y": 0, "w": 4, "h": 3 }
```

`200 OK` with the updated `Gadget`. The frontend batches drag-end position/size changes into
one `PATCH` per gadget rather than streaming intermediate positions.

### 4.6 Update gadget config

```http
PUT /api/v1/dashboards/11/gadgets/101
Content-Type: application/json

{
  "type": "SPRINT_BURNDOWN",
  "title": "Current sprint burndown",
  "config": { "sprintId": 45 },
  "x": 0, "y": 0, "w": 4, "h": 3
}
```

### 4.7 Remove a gadget

```http
DELETE /api/v1/dashboards/11/gadgets/101
```

`204 No Content`.

### 4.8 Fetch gadget data (the actual computed metric)

This is the endpoint each gadget component polls/re-fetches; it does **not** return the
`Gadget` row itself, only computed data.

```http
GET /api/v1/dashboards/11/gadgets/101/data
```

```json
{
  "type": "SPRINT_BURNDOWN",
  "sprint": { "id": 42, "name": "Sprint 14", "startDate": "2026-06-29", "endDate": "2026-07-13" },
  "series": {
    "ideal": [80, 74.2, 68.5, 62.8, 57.1, 51.4, 45.7, 40, 34.3, 28.6, 22.9, 17.1, 11.4, 5.7, 0],
    "actual": [80, 76, 76, 68, 68, 60, 55, 55, 47, 40, null, null, null, null, null]
  },
  "unit": "STORY_POINTS",
  "asOf": "2026-07-08T14:22:00Z"
}
```

```http
GET /api/v1/dashboards/11/gadgets/102/data
```

```json
{
  "type": "STATUS_PIE",
  "groupBy": "CATEGORY",
  "slices": [
    { "key": "TODO", "label": "To Do", "count": 18 },
    { "key": "IN_PROGRESS", "label": "In Progress", "count": 7 },
    { "key": "DONE", "label": "Done", "count": 42 }
  ],
  "total": 67,
  "asOf": "2026-07-08T14:22:00Z"
}
```

**Error — gadget references a deleted sprint:**

```json
{
  "type": "https://flowboard.dev/errors/not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "Sprint 42 referenced by gadget 101 no longer exists",
  "instance": "/api/v1/dashboards/11/gadgets/101/data"
}
```
The frontend renders this as an inline gadget-level error card (see [§6](#6-frontend)) rather
than failing the whole dashboard.

### 4.9 Share / change visibility

```http
PATCH /api/v1/dashboards/11
Content-Type: application/json

{ "visibility": "WORKSPACE" }
```

`200 OK`. Returns `403` (RFC-7807) if the acting user is not `ownerId` and not `ADMIN`.

### 4.10 Delete a dashboard

```http
DELETE /api/v1/dashboards/11
```

`204 No Content`. Returns `409 Conflict` if `isDefault = true` and it is the user's only
dashboard (a user must always have at least one dashboard) — see rule 8.

## 5. Business rules

1. **Ownership.** Only `ownerId` (or a user with `role = ADMIN`) may add/remove/move gadgets,
   rename the dashboard, or change `visibility`. Other viewers get read-only access to gadget
   data.
2. **Visibility scoping.** `PRIVATE` = only the owner can see it. `PROJECT` = visible to any
   user who is a member of `projectId` (required, validated as `400` if missing). `WORKSPACE`
   = visible to every authenticated user.
3. **Grid bounds.** `x, y >= 0`; `x + w <= 12` (12-column grid); `w >= 2`, `h >= 2`. Violations
   return `400` with a field error on `x`/`w`.
4. **Overlap is allowed but discouraged.** The API does not reject overlapping gadgets (users
   may temporarily overlap while dragging); the frontend visually resolves overlap on drag-end
   using a compaction algorithm, then persists final positions via §4.5.
5. **`SPRINT_BURNDOWN` requires a concrete `sprintId`.** There is no "auto-pick active
   sprint" — if the referenced sprint is deleted or belongs to a different board than
   intended, the gadget errors per §4.8 rather than silently switching sprints.
6. **Data gadgets are scoped by project membership, not dashboard visibility.** A `WORKSPACE`
   dashboard can still contain a `STATUS_PIE` gadget scoped to a project the viewer cannot
   access; in that case `/data` returns `403` for that gadget only, the rest of the dashboard
   renders normally.
7. **Computed, never stored.** Gadget `/data` responses are never persisted; every request
   recomputes from current `Issue`/`Sprint`/`Comment` state. Dashboards intentionally have no
   caching layer in v1 (see [Future enhancements](#8-future-enhancements)).
8. **Every user always has ≥1 dashboard.** Deleting a user's last remaining dashboard is
   rejected (`409`); a new user is seeded with one default `PRIVATE` "My Dashboard" containing
   an `ASSIGNED_TO_ME` gadget.
9. **At most one default per user.** Setting `isDefault = true` on one dashboard unsets it on
   any other dashboard owned by the same user (server-side, atomic).
10. **`CREATED_VS_RESOLVED` "resolved" means status category transition, not issue type.**
    An issue counts as resolved on the date its `Status.category` becomes `DONE`, taken from
    the issue's transition history (see [workflows.md](./workflows.md)), not from `updatedAt`.
11. **Gadget `title` override is purely cosmetic** and does not affect `/data` computation or
    caching keys.

## 6. Frontend

- **Route:** `/dashboards` — dashboard picker (list/switcher) plus the active dashboard grid.
  `/dashboards/[id]` deep-links to a specific dashboard.
- **Key components** (`frontend/components/dashboards/`):
  - `DashboardGrid` — CSS-grid-backed 12-column layout using `@dnd-kit` for drag-and-resize;
    persists via `PATCH .../gadgets/{id}` on drag-end (debounced, one call per moved gadget).
  - `GadgetShell` — common chrome (title, `⋮` menu: Edit, Duplicate, Remove) wrapping every
    gadget; owns the loading/error/empty states so individual gadgets stay presentation-only.
  - `gadgets/SprintBurndownGadget`, `gadgets/VelocityGadget`, `gadgets/StatusPieGadget`,
    `gadgets/PriorityBarGadget`, `gadgets/AssignedToMeGadget`, `gadgets/RecentActivityGadget`,
    `gadgets/CreatedVsResolvedGadget` — one component per `GadgetType`, each an SVG chart from
    `components/charts` or a list view.
  - `AddGadgetDialog` — type picker + type-specific config form (react-hook-form + zod,
    schema per gadget type mirroring §3.3).
  - `DashboardShareDialog` — visibility radio (`PRIVATE`/`PROJECT`/`WORKSPACE`) + project
    picker when `PROJECT` is selected.
- **Data fetching:** TanStack Query, one `useQuery` per gadget keyed on
  `["gadget-data", gadgetId]`, so a slow gadget (e.g. `RECENT_ACTIVITY` on a busy project)
  never blocks the rest of the grid from rendering. Dashboard shell query key:
  `["dashboard", dashboardId]`.
- **Loading state:** `GadgetShell` shows a skeleton matching the gadget's `w`/`h` while its
  `/data` query is pending, so the grid doesn't reflow when data arrives.
- **Empty state:** a dashboard with zero gadgets shows a centered "Add your first gadget"
  prompt with the `AddGadgetDialog` trigger. `ASSIGNED_TO_ME` and `RECENT_ACTIVITY` gadgets
  render their own empty state ("No issues assigned to you" / "No recent activity") when
  `/data` returns an empty array.
- **Error state:** a gadget whose `/data` call fails (404/403/500) renders an inline error
  card inside its own `GadgetShell` with a "Retry" button — it never fails the whole page.
- **Interactions:** drag to move (grid snaps to cell boundaries), drag handle at the
  bottom-right corner to resize, `⋮` menu to edit config or remove, "Add gadget" button opens
  the type picker.

## 7. Testing

### Backend (JUnit 5)

- `DashboardServiceTest`: creating a dashboard defaults `visibility = PRIVATE` when omitted.
- `DashboardServiceTest`: setting `isDefault = true` unsets the previous default for the same
  owner.
- `DashboardServiceTest`: deleting a user's last dashboard throws a domain exception mapped to
  `409`.
- `GadgetServiceTest`: adding a gadget with `x + w > 12` is rejected.
- `GadgetServiceTest`: adding a gadget with `type` outside `GadgetType` is rejected at the DTO
  validation layer.
- `GadgetDataServiceTest` (one per gadget type):
  - `SPRINT_BURNDOWN`: ideal line is computed from sprint working days; actual line reflects
    remaining story points per day from issue transition history.
  - `VELOCITY`: only `CLOSED` sprints are included; committed = sum of story points at sprint
    start, completed = sum of story points in `DONE`-category issues at sprint close.
  - `STATUS_PIE` / `PRIORITY_BAR`: grouping counts sum to the project's total issue count.
  - `ASSIGNED_TO_ME`: returns only issues where `assigneeId` matches the requesting user.
  - `CREATED_VS_RESOLVED`: an issue transitioned to `DONE` and back to `IN_PROGRESS` within
    the window is not double-counted as resolved.
- `DashboardControllerTest` (`@WebMvcTest`): `GET /dashboards` returns only dashboards visible
  to the acting user (owned, or `PROJECT`-shared for their projects, or `WORKSPACE`).
- `DashboardControllerTest`: `PATCH /dashboards/{id}` by a non-owner, non-admin user returns
  `403` with an RFC-7807 body.
- `DashboardControllerTest`: `GET /dashboards/{id}/gadgets/{gid}/data` for a gadget pointing
  at a deleted sprint returns `404` with a descriptive `detail`.
- Integration test: create dashboard → add gadget → fetch `/data` → delete gadget → verify
  `GET /dashboards/{id}` no longer lists it.

### Frontend (Playwright)

- Load `/dashboards` with no dashboards seeded → empty state with "Add your first gadget" CTA
  is visible.
- Add a `STATUS_PIE` gadget via `AddGadgetDialog` → gadget appears in the grid and renders a
  pie chart matching the mocked `/data` fixture.
- Drag a gadget to a new grid position → verify a `PATCH .../gadgets/{id}` request fires with
  the expected `x`/`y`.
- Resize a gadget via its handle → verify `w`/`h` update and the chart re-renders without
  layout shift of sibling gadgets.
- Mock `/gadgets/{id}/data` to return `404` → assert the gadget shows an inline error card
  with a "Retry" button, and sibling gadgets still render normally.
- Change dashboard visibility to `PROJECT` and pick a project → reload as a project member →
  dashboard is visible in their `/dashboards` list.
- Remove a gadget via the `⋮` menu → gadget disappears from the grid and a confirmation toast
  is shown.

## 8. Future enhancements

- Server-side caching/materialization of expensive gadgets (e.g. `RECENT_ACTIVITY` on large
  projects) with a short TTL, instead of recomputing on every `/data` call.
- Cross-project "portfolio" gadgets that aggregate multiple `projectId`s in one chart.
- Scheduled dashboard email/Slack digests (ties into `AutomationTrigger = SCHEDULED`, see
  [automation.md](./automation.md)).
- Gadget-level export (PNG/CSV) and full-dashboard PDF export.
- Custom/user-defined gadgets beyond the fixed `GadgetType` set (e.g. saved JQL-lite query
  gadgets, referencing [task-management.md](./task-management.md) search).
- Real-time gadget updates via WebSocket push instead of client polling/refetch-on-focus.
