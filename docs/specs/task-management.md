# Task Management

## 1. Overview

Task Management owns the `Issue` entity itself — the single most central object in
Flowboard. Every other feature ([Boards](./boards.md), [Timeline](./timeline.md),
[Calendar](./calendar.md), [Dashboards](./dashboards.md), [Automation](./automation.md),
[Dependencies](./dependencies.md)) reads and writes `Issue` rows but none of them own its
core lifecycle: creation, typing, assignment, editing, sub-tasking, commenting, labeling,
prioritizing, searching, and bulk mutation. This spec is that lifecycle.

An `Issue` is typed (`EPIC` \| `STORY` \| `TASK` \| `BUG` \| `SUBTASK`), keyed with a stable
human-readable identifier (`FLOW-42`), and moves through a project's `Workflow` via
`Status`. It is the row that a board card, a timeline bar, and a calendar chip all represent
different views of.

## 2. User stories

- As a **reporter**, I want to create an issue with a summary, type, and description so that
  work is tracked from the moment it's identified.
- As a **team lead**, I want to assign an issue to a teammate so that ownership is clear.
- As a **developer**, I want to break a story into sub-tasks so that I can track granular
  technical steps without inflating the story itself.
- As a **developer**, I want to comment on an issue so that discussion stays attached to the
  work instead of scattered across chat.
- As a **team member**, I want to label issues (e.g. `frontend`, `tech-debt`) so that I can
  group and filter across the ad-hoc categories that matter to my team.
- As a **team member**, I want to set a priority so that triage reflects urgency, not just
  creation order.
- As a **team member**, I want to search issues with a compact query syntax ("JQL-lite") so
  that I can find exactly the slice of work I care about without a dozen dropdown filters.
- As a **team lead**, I want to bulk-transition or bulk-assign a set of search results so
  that routine cleanup doesn't require opening each issue.
- As a **QA engineer**, I want to convert a bug's investigation into linked sub-tasks so that
  the fix, the test, and the regression check are each independently trackable.
- As a **project admin**, I want an issue's key to be permanent and never reused, even after
  the issue is deleted, so that references in commits/docs stay valid.

## 3. Domain model

Task Management owns `Issue` and `Comment`, both defined in
[`../architecture.md §2`](../architecture.md). `Status`/`Workflow` are owned by
[workflows.md](./workflows.md); `IssueLink` is owned by
[dependencies.md](./dependencies.md); board presentation (`rank` consumption, columns) is
owned by [boards.md](./boards.md).

```
Project 1───* Issue *──1 Status
                │  │
                │  ├──* Comment
                │  └──1 Issue (parent — Epic▸Story▸Sub-task)
                │
                └── labels: string[]
```

### 3.1 Issue

| Field | Type | Notes |
|---|---|---|
| `id` | Long | PK |
| `key` | String | `<PROJECT.key>-<seq>`, e.g. `FLOW-42`. Immutable, never reused |
| `projectId` | Long | FK → Project |
| `type` | IssueType | `EPIC` \| `STORY` \| `TASK` \| `BUG` \| `SUBTASK` |
| `summary` | String | Required, max 255 chars |
| `description` | String (text) | Optional, Markdown-formatted |
| `statusId` | Long | FK → Status; defaults to the workflow's initial status on creation |
| `priority` | Priority | `HIGHEST` \| `HIGH` \| `MEDIUM` \| `LOW` \| `LOWEST`; default `MEDIUM` |
| `assigneeId` | Long, nullable | FK → User |
| `reporterId` | Long | FK → User; set to the creating user, editable by admins only |
| `storyPoints` | Integer, nullable | Estimation unit; only meaningful for `STORY`/`TASK`/`BUG` |
| `sprintId` | Long, nullable | FK → Sprint (Scrum boards only); see [boards.md](./boards.md) |
| `parentId` | Long, nullable | FK → Issue; Epic▸Story▸Sub-task hierarchy |
| `startDate` / `dueDate` | LocalDate, nullable | Consumed by [Timeline](./timeline.md) and [Calendar](./calendar.md) |
| `rank` | String | LexoRank-style ordering key; see [boards.md §3.4](./boards.md#34-ranking-issuerank) |
| `labels` | String[] | Free-text tags, no separate `Label` entity in v1 |
| `createdAt` / `updatedAt` | Instant | audit |

### 3.2 Comment

| Field | Type | Notes |
|---|---|---|
| `id` | Long | PK |
| `issueId` | Long | FK → Issue |
| `authorId` | Long | FK → User |
| `body` | String (text) | Markdown-formatted |
| `createdAt` / `updatedAt` | Instant | `updatedAt` changes only when a comment is edited |

### 3.3 Hierarchy rules by type

| Parent type | Allowed child types |
|---|---|
| `EPIC` | `STORY`, `TASK`, `BUG` |
| `STORY` / `TASK` / `BUG` | `SUBTASK` |
| `SUBTASK` | *(none — sub-tasks cannot have children)* |

A `parentId` pointing at a type not in this table is rejected (see §5.5).

## 4. API

All endpoints are under `/api/v1` per [`../architecture.md §3`](../architecture.md).

### 4.1 Create an issue

```http
POST /api/v1/issues
Content-Type: application/json

{
  "projectId": 3,
  "type": "STORY",
  "summary": "Add drag-and-drop card reordering",
  "description": "Cards should be re-rankable within a column via @dnd-kit.",
  "priority": "HIGH",
  "assigneeId": 8,
  "storyPoints": 5,
  "labels": ["frontend", "dnd"]
}
```

```json
{
  "id": 501,
  "key": "FLOW-42",
  "projectId": 3,
  "type": "STORY",
  "summary": "Add drag-and-drop card reordering",
  "description": "Cards should be re-rankable within a column via @dnd-kit.",
  "statusId": 1,
  "priority": "HIGH",
  "assigneeId": 8,
  "reporterId": 2,
  "storyPoints": 5,
  "sprintId": null,
  "parentId": null,
  "startDate": null,
  "dueDate": null,
  "rank": "n",
  "labels": ["frontend", "dnd"],
  "createdAt": "2026-07-08T10:00:00Z",
  "updatedAt": "2026-07-08T10:00:00Z"
}
```

### 4.2 Get / edit an issue

Lookups accept either the numeric `id` or the business `key`:

```http
GET /api/v1/issues/FLOW-42
```

```http
PATCH /api/v1/issues/FLOW-42
Content-Type: application/json

{ "assigneeId": 11, "priority": "HIGHEST" }
```

```json
{ "id": 501, "key": "FLOW-42", "assigneeId": 11, "priority": "HIGHEST", "updatedAt": "2026-07-08T16:20:00Z" }
```

`PATCH` is a partial update — only supplied fields change. `PUT` performs a full replace and
requires every writable field.

### 4.3 Sub-tasks

```http
POST /api/v1/issues
Content-Type: application/json

{
  "projectId": 3,
  "type": "SUBTASK",
  "parentId": 501,
  "summary": "Write Playwright drag test",
  "priority": "MEDIUM"
}
```

```json
{
  "id": 545,
  "key": "FLOW-77",
  "type": "SUBTASK",
  "parentId": 501,
  "summary": "Write Playwright drag test",
  "statusId": 1,
  "priority": "MEDIUM",
  "createdAt": "2026-07-08T16:25:00Z"
}
```

```http
GET /api/v1/issues?parentId=501
```

Returns a `Page<Issue>` of the sub-tasks (see §4.6 for the envelope shape).

### 4.4 Comments

```http
POST /api/v1/issues/FLOW-42/comments
Content-Type: application/json

{ "body": "Verified this works with touch input too." }
```

```json
{
  "id": 88,
  "issueId": 501,
  "authorId": 2,
  "body": "Verified this works with touch input too.",
  "createdAt": "2026-07-08T16:30:00Z",
  "updatedAt": "2026-07-08T16:30:00Z"
}
```

```http
GET /api/v1/issues/FLOW-42/comments?page=0&size=20&sort=createdAt,desc
PATCH /api/v1/comments/88
DELETE /api/v1/comments/88
```

### 4.5 Transitions (status changes)

Status changes always go through the transitions endpoint, never a raw `PATCH` of
`statusId` (see [workflows.md](./workflows.md) for transition validation):

```http
POST /api/v1/issues/FLOW-42/transitions
Content-Type: application/json

{ "transitionId": 12 }
```

```json
{ "id": 501, "key": "FLOW-42", "statusId": 2, "updatedAt": "2026-07-08T16:35:00Z" }
```

Error — illegal transition:

```json
{
  "type": "https://flowboard.dev/errors/illegal-transition",
  "title": "Transition not allowed",
  "status": 409,
  "detail": "No transition 12 exists from status 'Done' on workflow 'FLOW default'.",
  "instance": "/api/v1/issues/FLOW-42/transitions"
}
```

### 4.6 Search ("JQL-lite")

```http
GET /api/v1/issues/search?jql=project = FLOW AND status != Done AND assignee = currentUser() ORDER BY priority DESC&page=0&size=25
```

```json
{
  "content": [
    {
      "id": 501, "key": "FLOW-42", "type": "STORY", "summary": "Add drag-and-drop card reordering",
      "statusId": 2, "priority": "HIGHEST", "assigneeId": 8, "labels": ["frontend", "dnd"]
    }
  ],
  "totalElements": 4,
  "totalPages": 1,
  "number": 0,
  "size": 25
}
```

Grammar (v1 subset):

```
query      := clause (("AND" | "OR") clause)*
clause     := field operator value
field      := project | type | status | priority | assignee | reporter
            | label | sprint | text | key
operator   := "=" | "!=" | "IN" | "NOT IN" | "~"   (~ = contains, for `text`)
value      := literal | "(" literal ("," literal)* ")" | "currentUser()"
order      := "ORDER BY" field ("ASC" | "DESC")
```

Plain non-JQL free text is also accepted as a fallback: `GET /issues/search?q=drag+drop`
performs a `text ~` search across `summary`/`description`/`key`.

Error — malformed query:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json
```

```json
{
  "type": "https://flowboard.dev/errors/invalid-query",
  "title": "Invalid search query",
  "status": 400,
  "detail": "Unexpected token 'Doen' at position 17 — did you mean 'Done'?",
  "instance": "/api/v1/issues/search",
  "errors": [
    { "field": "jql", "message": "unrecognized status value 'Doen'" }
  ]
}
```

### 4.7 Bulk actions

```http
POST /api/v1/issues/bulk
Content-Type: application/json

{
  "issueIds": [501, 512, 520],
  "action": "ASSIGN",
  "params": { "assigneeId": 11 }
}
```

```json
{
  "requested": 3,
  "succeeded": 3,
  "failed": 0,
  "results": [
    { "issueId": 501, "status": "OK" },
    { "issueId": 512, "status": "OK" },
    { "issueId": 520, "status": "OK" }
  ]
}
```

`action ∈ {ASSIGN, TRANSITION, SET_PRIORITY, ADD_LABEL, REMOVE_LABEL, DELETE}`. Partial
failure returns `200` with a per-item breakdown rather than failing the whole batch:

```json
{
  "requested": 3,
  "succeeded": 2,
  "failed": 1,
  "results": [
    { "issueId": 501, "status": "OK" },
    { "issueId": 512, "status": "OK" },
    { "issueId": 520, "status": "ERROR", "detail": "No transition 12 exists from status 'Done'." }
  ]
}
```

## 5. Business rules

1. `key` is generated server-side as `<Project.key>-<next sequence>` at creation time,
   monotonically increasing per project, and never reused — even if the issue is later
   deleted, its key is retired, not recycled.
2. `summary` is required, 1–255 characters. `description` is optional and unbounded (stored
   as text).
3. `type` is immutable after creation. Converting a `TASK` to a `BUG` (a common real-world
   need) is out of scope for v1 (see §8) — the workaround is create-new + link as
   `RELATES_TO` (see [dependencies.md](./dependencies.md)).
4. `statusId` defaults to the initial status of the issue's project workflow and cannot be
   set directly at creation via `POST /issues` — it always starts at the workflow's entry
   point; changing it afterward requires `POST /issues/{id}/transitions`.
5. `parentId` must reference an issue of an allowed parent type per §3.3's table, and must
   belong to the **same project** as the child. Violating either returns `422`.
6. A `SUBTASK` cannot itself have a `parentId` pointing at another `SUBTASK` (no
   multi-level sub-tasking).
7. Deleting an issue with sub-tasks cascades to delete the sub-tasks (with a confirmation
   step in the UI listing how many will be removed); deleting an `EPIC` does **not** cascade
   to its `STORY` children — it only detaches them (`parentId` set to `null`) since stories
   are independently meaningful work items.
8. `reporterId` is set to the creating user automatically and is not client-settable at
   creation; it may be reassigned afterward only by a user with `ADMIN` role.
9. `assigneeId` may be `null` (unassigned) at any time; unassigning is a valid `PATCH`.
10. `labels` are free-text strings, case-preserved but matched case-insensitively in search;
    duplicates within one issue's `labels` array are silently deduplicated on write.
11. `storyPoints` must be a non-negative integer when present; `null` means "not estimated."
    It has no meaning for `EPIC` or `SUBTASK` types and is ignored (not summed) by any
    rollup that isn't explicitly epic-progress ([timeline.md §5.4](./timeline.md#5-business-rules)).
12. Comments are immutable in `authorId` and `issueId` — editing a comment can only change
    `body`; the API never allows re-attributing a comment to a different author or issue.
13. JQL-lite field names and operators are validated against the grammar in §4.6; unknown
    fields, unknown enum values, or syntax errors return `400` with a descriptive `detail`
    (best-effort "did you mean" suggestions for near-miss enum values, as shown in §4.6).
14. Bulk actions are processed atomically **per item**, not as a single transaction across
    the whole batch — one item's failure (e.g. an illegal transition) does not roll back or
    block the others (see §4.7's partial-failure example).
15. `DELETE` as a bulk action requires the strongest confirmation in the UI (see §6) since it
    is irreversible and, per rule 7, may cascade to sub-tasks.
16. Search results and bulk-action targets always respect project boundaries implied by the
    query — there is no cross-tenant leakage even if a caller crafts a query without an
    explicit `project =` clause (results are scoped to projects the user can access).

## 6. Frontend

- **Routes:** issue detail renders as a slide-over panel from any list view ([Boards](./boards.md),
  [Timeline](./timeline.md), [Calendar](./calendar.md)) and also as a standalone deep-linkable
  route `/issues/[key]`. Search results live at `/issues/search?jql=...`.
- **Key components** (`frontend/components/issues/`):
  - `IssueDetailPanel` — the full editable view: summary, description (Markdown editor),
    type/priority/status chips, assignee/reporter pickers, labels, story points, dates,
    sub-task list, `IssueLinksPanel` (from [dependencies.md](./dependencies.md)), comment
    thread.
  - `CreateIssueDialog` — react-hook-form + zod; type-conditional fields (e.g. `parentId`
    picker only shown for `SUBTASK`, story points hidden for `EPIC`).
  - `SubtaskList` — inline checklist-style list under a parent issue with an "+ Add sub-task"
    quick-create row (summary-only, inherits parent's project/sprint).
  - `CommentThread` / `CommentComposer` — Markdown-rendered comment list + composer with
    edit/delete affordances scoped to the comment's author.
  - `LabelPicker` — typeahead + free-entry chip input over previously used labels in the
    project (no separate label management screen in v1).
  - `PriorityIcon` / `IssueTypeIcon` — shared small icon components used across Boards,
    Timeline, Calendar, and search results for visual consistency.
  - `SearchBar` — dual-mode: a structured filter-builder that compiles to JQL-lite under the
    hood, plus a raw JQL-lite text input for power users (toggle between the two).
  - `SearchResultsTable` — sortable, paginated table with row checkboxes feeding
    `BulkActionBar`.
  - `BulkActionBar` — appears when ≥1 row is checked; offers Assign / Transition / Set
    priority / Add label / Remove label / Delete, each opening a small param picker before
    calling `POST /issues/bulk`.
- **Interactions:** editing any field in `IssueDetailPanel` auto-saves on blur (optimistic,
  `PATCH` per field) rather than requiring an explicit "Save" button, consistent with the
  rest of the app's inline-edit philosophy.
- **Loading state:** `IssueDetailPanel` shows a skeleton (title bar, chip row, description
  block) while `GET /issues/{key}` is in flight; `SearchResultsTable` shows skeleton rows.
- **Empty state:** `SubtaskList` with zero sub-tasks shows "No sub-tasks yet"; search with
  zero results shows "No issues match this query" plus the parsed JQL echoed back for
  verification.
- **Error state:** invalid JQL shows the `400` `detail` message inline under `SearchBar`
  instead of an empty results table; a failed field auto-save reverts the field's optimistic
  value and shows a small inline "failed to save, retry" affordance next to that field.

## 7. Testing

### Backend (JUnit 5)

- `IssueServiceTest` — creating an issue assigns the next sequential `key` for its project
  and starts at the workflow's initial `statusId`.
- `IssueServiceTest` — deleting a project's last issue and creating a new one does not reuse
  the deleted issue's key (sequence never rewinds).
- `IssueServiceTest` — creating a `SUBTASK` with `parentId` pointing at another `SUBTASK` is
  rejected with `422`.
- `IssueServiceTest` — creating a child with a `parentId` from a different project is
  rejected with `422`.
- `IssueServiceTest` — deleting an `EPIC` detaches (nulls `parentId` on) its `STORY`
  children rather than deleting them; deleting a `STORY` cascades to delete its `SUBTASK`
  children.
- `IssueServiceTest` — `labels` write path deduplicates case-sensitively-identical entries
  within a single request.
- `CommentServiceTest` — editing a comment updates `body` and `updatedAt` but leaves
  `authorId`/`issueId`/`createdAt` unchanged.
- `JqlParserTest` — parses `project = FLOW AND status != Done ORDER BY priority DESC` into
  the expected clause tree; rejects an unknown field with a descriptive parse error.
- `JqlParserTest` — `assignee = currentUser()` resolves to the acting user's id from the
  request's audit header.
- `IssueSearchServiceTest` — a query with no explicit `project =` clause still scopes results
  to the caller's accessible projects.
- `BulkActionServiceTest` — a batch of 3 issues where one has an illegal transition returns
  `succeeded: 2, failed: 1` with a per-item `results` breakdown, and the 2 valid transitions
  are actually persisted despite the 1 failure.
- `IssueControllerTest` (`@WebMvcTest`) — `GET /issues/FLOW-42` and `GET /issues/501` (by
  key and by numeric id) return the same representation.
- `IssueControllerTest` — `POST /issues/{id}/transitions` with an illegal transition id
  returns `409` with the `illegal-transition` problem type.

### Frontend (Playwright, `frontend/e2e/task-management.spec.ts`)

- Creates a `STORY` via `CreateIssueDialog` and asserts it appears with the returned `key` in
  the resulting detail panel.
- Adds a sub-task via `SubtaskList`'s inline quick-create and asserts it appears in the list
  with a `SUBTASK` type icon.
- Posts a comment via `CommentComposer` and asserts it renders in `CommentThread` with the
  current user's name and a relative timestamp.
- Edits an existing comment and asserts the edited badge/timestamp updates without changing
  the author.
- Types a JQL-lite query into `SearchBar` and asserts `SearchResultsTable` renders only
  matching rows; types a malformed query and asserts the inline parse error renders instead
  of an empty table.
- Selects 2 rows in `SearchResultsTable`, opens `BulkActionBar`, bulk-assigns them, and
  asserts both rows show the new assignee avatar after refetch.
- Attempts a bulk delete and asserts a confirmation dialog names the count and any cascading
  sub-tasks before the request fires.
- Auto-saves a priority change in `IssueDetailPanel` (select a new value, blur) and asserts a
  `PATCH` fires and no explicit save click was required.

## 8. Future enhancements

- Changing `type` after creation (e.g. `TASK` → `BUG`) with automatic re-validation of
  type-specific fields.
- A first-class `Label` entity (colors, project scoping, rename-everywhere) instead of
  free-text strings.
- Saved searches / named JQL-lite filters shareable across a team.
- @mentions in comments with notification fan-out.
- Rich attachments (files/images) on issues and comments.
- Full JQL parity (nested parentheses, functions beyond `currentUser()`, date-math like
  `dueDate <= endOfWeek()`).
- Bulk `PATCH` for arbitrary field sets beyond the fixed `action` enum in §4.7.
