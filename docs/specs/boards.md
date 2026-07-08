# Boards

## 1. Overview

Boards are the primary day-to-day working surface in Flowboard. Every `Project` has one or
more `Board`s that visualize its `Issue`s as cards moving through the columns of a
`Workflow`. Flowboard supports two board flavors driven by `Project.type`:

- **Scrum boards** — work is pulled from a `Backlog` into time-boxed `Sprint`s; the board
  shows only the issues in the *active* sprint.
- **Kanban boards** — a single continuous flow; the board shows all unresolved issues for
  the project (optionally scoped by a saved filter), governed by per-column WIP limits.

Boards exist to make status visible and to make re-prioritization (drag-and-drop) cheap.
They read the same `Issue` and `Status` data used by [Timeline](./timeline.md),
[Calendar](./calendar.md), and [Dashboards](./dashboards.md) — a board never owns issue data,
it only owns the *presentation* (columns, WIP limits, swimlanes, filters) of that data.

## 2. User stories

- As a **developer**, I want to drag a card from "In Progress" to "Done" so that its status
  updates without opening the issue.
- As a **developer**, I want to reorder cards within a column by dragging so that my team
  agrees on what to work on next.
- As a **Scrum Master**, I want to start a sprint with a subset of the backlog so that the
  team commits to a fixed scope for the iteration.
- As a **Scrum Master**, I want to complete a sprint and have incomplete issues automatically
  roll over to the next sprint (or back to the backlog) so that nothing is silently dropped.
- As a **team lead**, I want to set a WIP limit of 3 on "In Review" so that the board visibly
  flags when reviewers are overloaded.
- As a **project admin**, I want to add or rename a column and map it to a workflow status so
  that the board reflects our process.
- As a **QA engineer**, I want to swimlane the board by assignee so that I can see each
  person's workload at a glance.
- As a **team member**, I want to apply a quick filter ("Only my issues", "Bugs only") so
  that I can focus on relevant cards without leaving the board.
- As a **product owner**, I want to groom the backlog (rank, estimate, assign to sprint)
  separately from the active board so that planning doesn't disturb work in flight.

## 3. Domain model

Boards reuse the canonical entities defined in [`../architecture.md §2`](../architecture.md).
This feature owns `Board`, `BoardColumn`, `Sprint`, and the `Issue.rank` ordering scheme; it
does not own `Status`/`Workflow` (see [workflows.md](./workflows.md)) or `Issue` core fields
(see [task-management.md](./task-management.md)).

```
Project 1───* Board 1───* BoardColumn ──1 Status
                │
                └──* Sprint (Scrum only) ──* Issue
```

### 3.1 Board

| Field | Type | Notes |
|---|---|---|
| `id` | Long | PK |
| `projectId` | Long | FK → Project |
| `name` | String | e.g. "FLOW board" |
| `type` | ProjectType | `SCRUM` \| `KANBAN`, inherited from the project at creation time |
| `createdAt` / `updatedAt` | Instant | audit |

A project may have more than one board (e.g. a team-scoped Kanban board alongside the
project's default Scrum board), but exactly one board is flagged as the project's default
and is what `/boards?projectId=` returns first.

### 3.2 BoardColumn

| Field | Type | Notes |
|---|---|---|
| `id` | Long | PK |
| `boardId` | Long | FK → Board |
| `name` | String | Column header, independent of the status name (e.g. status `IN_PROGRESS` shown as "Doing") |
| `orderIndex` | Integer | 0-based left-to-right position |
| `wipLimit` | Integer, nullable | `null` = no limit |
| `statusId` | Long | FK → Status. Each column maps to **exactly one** status |

Multiple columns may not map to the same status; a status may be unmapped only if it is not
yet assigned to any column (it simply won't render on the board until it is).

### 3.3 Sprint

| Field | Type | Notes |
|---|---|---|
| `id` | Long | PK |
| `boardId` | Long | FK → Board (Scrum boards only) |
| `name` | String | e.g. "Sprint 14" |
| `goal` | String, nullable | Free-text sprint goal |
| `startDate` / `endDate` | LocalDate | Set on `start`, immutable once `ACTIVE` |
| `state` | SprintState | `FUTURE` \| `ACTIVE` \| `CLOSED` |

### 3.4 Ranking (`Issue.rank`)

Card order within a column (and backlog order) is stored on `Issue.rank`, a
**LexoRank-style** string: a base-36 alphanumeric key where every value has infinitely many
values that sort between it and its neighbors (e.g. moving a card between rank `"m"` and
`"n"` produces `"mn"` or similar via midpoint bisection, not a numeric shift). This lets a
single drag-and-drop re-rank one row with a single-row `UPDATE`, without renumbering
siblings. Ranks are scoped **per board** — the same issue can hold a different rank on two
different boards it appears on (e.g. its project's default board vs. a team-filtered board),
though v1 stores a single global `rank` per issue (see [§5.9](#5-business-rules)).

## 4. API

All endpoints are under `/api/v1` per [`../architecture.md §3`](../architecture.md).

### 4.1 Get a board with its columns

```http
GET /api/v1/boards/12
```

```json
{
  "id": 12,
  "projectId": 3,
  "name": "FLOW board",
  "type": "SCRUM",
  "createdAt": "2026-01-14T09:00:00Z",
  "updatedAt": "2026-06-02T11:15:00Z"
}
```

```http
GET /api/v1/boards/12/columns
```

```json
[
  { "id": 101, "boardId": 12, "name": "To Do",       "orderIndex": 0, "wipLimit": null, "statusId": 1 },
  { "id": 102, "boardId": 12, "name": "In Progress",  "orderIndex": 1, "wipLimit": 5,    "statusId": 2 },
  { "id": 103, "boardId": 12, "name": "In Review",    "orderIndex": 2, "wipLimit": 3,    "statusId": 4 },
  { "id": 104, "boardId": 12, "name": "Done",         "orderIndex": 3, "wipLimit": null, "statusId": 3 }
]
```

### 4.2 Get the active sprint's issues for the board

```http
GET /api/v1/issues?boardId=12&sprintId=active&page=0&size=50&sort=rank,asc
```

```json
{
  "content": [
    {
      "id": 501,
      "key": "FLOW-42",
      "projectId": 3,
      "type": "STORY",
      "summary": "Add drag-and-drop card reordering",
      "statusId": 2,
      "priority": "HIGH",
      "assigneeId": 8,
      "reporterId": 2,
      "storyPoints": 5,
      "sprintId": 14,
      "parentId": 490,
      "startDate": "2026-07-06",
      "dueDate": "2026-07-17",
      "rank": "m",
      "labels": ["frontend", "dnd"]
    }
  ],
  "totalElements": 23,
  "totalPages": 1,
  "number": 0,
  "size": 50
}
```

### 4.3 Move / reorder a card (drag-and-drop)

Dragging a card to a new column and/or position issues a single rank + status update:

```http
POST /api/v1/issues/501/rank
Content-Type: application/json

{
  "beforeIssueId": 498,
  "afterIssueId": 503,
  "statusId": 4
}
```

`beforeIssueId` / `afterIssueId` identify the new neighbors in the target column
(either may be `null` when dropping at the start/end of the column). The server computes the
new midpoint `rank` and, if `statusId` differs from the issue's current status, performs the
same [workflow transition](./workflows.md) check as `POST /issues/{id}/transitions`.

```json
{
  "id": 501,
  "key": "FLOW-42",
  "statusId": 4,
  "rank": "mg",
  "updatedAt": "2026-07-08T14:31:02Z"
}
```

Error — dropping into a column whose WIP limit is already met:

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json
```

```json
{
  "type": "https://flowboard.dev/errors/wip-limit-exceeded",
  "title": "WIP limit exceeded",
  "status": 409,
  "detail": "Column 'In Review' has a WIP limit of 3 and already contains 3 issues.",
  "instance": "/api/v1/issues/501/rank",
  "errors": [
    { "field": "statusId", "message": "target column is at its WIP limit" }
  ]
}
```

### 4.4 Manage columns

```http
POST /api/v1/boards/12/columns
Content-Type: application/json

{ "name": "Blocked", "orderIndex": 2, "wipLimit": 4, "statusId": 5 }
```

```http
PATCH /api/v1/board-columns/103
Content-Type: application/json

{ "wipLimit": 4 }
```

```http
DELETE /api/v1/board-columns/103
```

Deleting a column that still has a status containing issues is rejected:

```json
{
  "type": "https://flowboard.dev/errors/column-not-empty",
  "title": "Column has issues",
  "status": 409,
  "detail": "Column 'In Review' maps to status IN_REVIEW which has 3 open issues. Move them first.",
  "instance": "/api/v1/board-columns/103"
}
```

### 4.5 Sprint lifecycle

```http
POST /api/v1/sprints
Content-Type: application/json

{ "boardId": 12, "name": "Sprint 15", "goal": "Ship dependency graph UI" }
```

```json
{ "id": 15, "boardId": 12, "name": "Sprint 15", "goal": "Ship dependency graph UI", "startDate": null, "endDate": null, "state": "FUTURE" }
```

```http
POST /api/v1/sprints/15/start
Content-Type: application/json

{ "startDate": "2026-07-08", "endDate": "2026-07-22", "issueIds": [501, 502, 509] }
```

```json
{ "id": 15, "boardId": 12, "name": "Sprint 15", "state": "ACTIVE", "startDate": "2026-07-08", "endDate": "2026-07-22" }
```

Starting a sprint while another is already `ACTIVE` on the same board:

```json
{
  "type": "https://flowboard.dev/errors/sprint-already-active",
  "title": "Another sprint is active",
  "status": 409,
  "detail": "Sprint 14 is ACTIVE on board 12. Complete it before starting Sprint 15.",
  "instance": "/api/v1/sprints/15/start"
}
```

```http
POST /api/v1/sprints/14/complete
Content-Type: application/json

{ "incompleteIssuesStrategy": "MOVE_TO_BACKLOG" }
```

`incompleteIssuesStrategy ∈ {MOVE_TO_BACKLOG, MOVE_TO_NEXT_SPRINT}`. Response summarizes the
outcome:

```json
{
  "id": 14,
  "state": "CLOSED",
  "completedIssueCount": 9,
  "incompleteIssueCount": 2,
  "incompleteIssuesMovedTo": "BACKLOG"
}
```

### 4.6 Backlog

```http
GET /api/v1/issues?projectId=3&sprintId=none&page=0&size=50&sort=rank,asc
```

Returns unassigned-to-sprint issues (the backlog) using the same `Page<Issue>` envelope as
§4.2. Ranking, filtering, and quick filters use the same `rank` field and query params as the
board.

## 5. Business rules

1. A `BoardColumn.statusId` must belong to the `Workflow` attached to the column's board's
   project; assigning a status from a different workflow is rejected with `422`.
2. Two columns on the same board cannot map to the same `statusId`.
3. `wipLimit`, when set, must be ≥ 1. A `null` WIP limit means unlimited.
4. WIP limits are enforced only on the *destination* column of a move; moving a card **out**
   of an over-limit column is always allowed (this is how teams recover from an over-limit
   state).
5. A Kanban board has no `Sprint`s; `POST /sprints` against a Kanban board's `boardId` returns
   `422 Unprocessable Entity`.
6. Only one `Sprint` per board may be `ACTIVE` at a time.
7. `Sprint.startDate`/`endDate` are required to start a sprint and immutable afterward;
   rescheduling an active sprint requires completing and re-planning.
8. Completing a sprint requires `incompleteIssuesStrategy`; issues in a `DONE`-category
   status count as complete regardless of which column they visually sit in.
9. `Issue.rank` is a single value per issue in v1 (not per-board), so drag order on one board
   affects backlog order and any other board showing the same issue. Per-board ranks are
   tracked as a [future enhancement](#8-future-enhancements).
10. Reordering (`POST /issues/{id}/rank`) never changes `Issue.updatedAt`-triggering fields
    other than `rank`/`statusId`/`updatedAt` — it must not fire unrelated automation triggers
    like `FIELD_CHANGED` for fields the user didn't touch.
11. Moving a card to a column whose status has `category = DONE` and the issue has open
    [dependencies](./dependencies.md) blocking it produces a non-fatal *warning* in the
    response payload (`warnings: [...]`) but does not block the transition — Flowboard warns,
    it does not hard-block, unless a workflow validator says otherwise (see
    [workflows.md](./workflows.md)).
12. Deleting a `BoardColumn` is rejected while its mapped status still has issues (see §4.4).
13. Swimlanes are a client-side grouping (by assignee, epic, or a saved filter) computed over
    the same issue list; they introduce no new persisted entity.

## 6. Frontend

- **Route:** `/boards/[boardId]` (Scrum shows a sprint header + "Backlog" link; Kanban shows
  columns only). `/backlog` is the dedicated backlog-grooming view for Scrum projects.
- **Key components** (`frontend/components/boards/`):
  - `BoardView` — top-level layout, fetches columns + issues via TanStack Query.
  - `BoardColumn` — renders a column header (name, count, WIP limit badge that turns red at
    capacity) and its cards; a `@dnd-kit` `useDroppable` zone.
  - `IssueCard` — draggable (`useDraggable`) summary card: key, summary, type icon, avatar,
    priority icon, labels, story points.
  - `SwimlaneGroup` — optional wrapper that partitions `IssueCard`s by assignee/epic.
  - `QuickFilterBar` — toggle chips ("Only my issues", "Recently updated", by issue type).
  - `SprintHeader` — sprint name, goal, days remaining, "Complete sprint" button (Scrum only).
  - `BacklogList` — flat rank-ordered list with inline "add to sprint" affordance.
  - `StartSprintDialog` / `CompleteSprintDialog` — react-hook-form + zod forms for §4.5.
  - `ColumnSettingsDialog` — edit name/WIP limit/status mapping for a `BoardColumn`.
- **Interactions:** `@dnd-kit` `DndContext` at the `BoardView` level; `onDragEnd` computes
  `beforeIssueId`/`afterIssueId` from the drop position and calls the rank mutation
  optimistically (card moves immediately, rolls back on `409`/`422`). WIP-limit columns show
  an inline toast on rejected drops rather than a rollback flash.
- **Loading state:** column skeletons (4 gray placeholder cards per column) while the board
  and issue queries are in flight.
- **Empty state:** a column with zero cards renders a dashed drop-zone outline and "Drop
  issues here" hint instead of collapsing, so it stays a valid drop target.
- **Error state:** failed board fetch shows a full-page error card with retry; a failed
  individual move shows a toast and reverts the optimistic card position.

## 7. Testing

### Backend (JUnit 5)

- `BoardServiceTest` — moving a card computes a rank strictly between its two neighbors;
  moving to the first/last position produces a rank before/after the sole neighbor.
- `BoardServiceTest` — rejects a rank/move request when the destination column's WIP limit is
  already met; allows the move when leaving an over-limit column.
- `BoardColumnServiceTest` — rejects mapping two columns on the same board to one `statusId`.
- `BoardColumnServiceTest` — rejects deleting a column whose mapped status has open issues.
- `SprintServiceTest` — `start()` fails with a conflict when another sprint on the board is
  already `ACTIVE`.
- `SprintServiceTest` — `complete()` with `MOVE_TO_BACKLOG` clears `sprintId` on incomplete
  issues; with `MOVE_TO_NEXT_SPRINT` requires a target sprint and reassigns `sprintId`.
- `SprintServiceTest` — `start()` on a Kanban board's board id throws `422`.
- `BoardControllerTest` (`@WebMvcTest`) — `POST /issues/{id}/rank` returns `409` with the
  `wip-limit-exceeded` problem type and does not persist a rank change.
- `BoardControllerTest` — `GET /boards/{id}/columns` returns columns ordered by `orderIndex`.

### Frontend (Playwright, `frontend/e2e/boards.spec.ts`)

- Loads a Kanban board and asserts each column renders its seeded cards in rank order.
- Drags a card from "To Do" to "In Progress" and asserts the card re-renders in the new
  column and a `POST /issues/{id}/rank` request fires with the expected neighbors.
- Attempts to drop a card into a column at its WIP limit; asserts the card snaps back and a
  toast with "WIP limit" text appears.
- Starts a sprint via `StartSprintDialog`, selecting 3 backlog issues; asserts the board now
  shows those 3 issues and the sprint header shows "days remaining".
- Completes an active sprint with incomplete issues; asserts a summary dialog reports the
  completed/incomplete counts and the incomplete issues appear back in `/backlog`.
- Toggles the "Only my issues" quick filter and asserts non-matching cards disappear without
  a full page reload.

## 8. Future enhancements

- Per-board `Issue` rank (currently a single global rank field is shared across all boards
  the issue appears on).
- Multiple simultaneous swimlane strategies saved per-user as board view preferences.
- Sprint burndown auto-recalculation triggered directly from board moves (currently owned by
  [dashboards.md](./dashboards.md) polling).
- Column-level custom card layouts (choose which fields render on the card face).
- Cross-project boards (a board spanning more than one `Project`).
