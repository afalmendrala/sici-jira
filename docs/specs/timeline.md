# Timeline

## 1. Overview

The Timeline is Flowboard's Gantt-style scheduling view. It plots `Issue`s as horizontal bars
positioned by `startDate`/`dueDate` along a zoomable date axis, groups them by their
Epic ▸ Story hierarchy, and draws connector lines for `IssueLink` dependencies
(see [dependencies.md](./dependencies.md)) so a project manager can see at a glance whether
the plan is internally consistent — no story starts before the blocker it depends on
finishes, no epic's children run past the epic's own due date.

Unlike [Boards](./boards.md) (which show *current status*) and [Calendar](./calendar.md)
(which shows *due dates on a monthly/weekly grid*), the Timeline is the only view that shows
**duration** and **ordering** together, which is what makes it the home for progress
monitoring and schedule-risk detection at the project level.

## 2. User stories

- As a **project manager**, I want to see every epic as a row with its child stories nested
  underneath so that I understand how a large initiative breaks down over time.
- As a **project manager**, I want each issue rendered as a bar from its `startDate` to its
  `dueDate` so that I can see duration, not just a due-date dot.
- As a **project manager**, I want dependency lines drawn between bars so that I can see
  which issues are gating which.
- As a **project manager**, I want a warning indicator when a dependency's scheduling
  constraint is violated (a blocked issue starts before its blocker finishes) so that I can
  fix the plan before it becomes a real-world problem.
- As a **project manager**, I want to zoom between weeks, months, and quarters so that I can
  plan a two-week sprint in detail or eyeball a two-quarter roadmap.
- As a **project manager**, I want each epic's bar to show a progress fill (percentage of
  child story points in `DONE`-category statuses) so that I can monitor how a large piece of
  work is trending without opening every child issue.
- As a **project manager**, I want to drag a bar's edges to change its `startDate`/`dueDate`
  directly on the timeline so that replanning doesn't require opening the issue.
- As a **team lead**, I want to identify the critical path (the longest chain of dependent
  issues) so that I know which delays actually push out the project end date.
- As a **team member**, I want to filter the timeline to a single sprint or assignee so that
  the view isn't cluttered with work I'm not involved in.

## 3. Domain model

The Timeline is a read/aggregate view over existing entities defined in
[`../architecture.md §2`](../architecture.md); it introduces **no new persisted entity**. It
consumes:

- `Issue` — specifically `type`, `parentId`, `startDate`, `dueDate`, `statusId`, `sprintId`,
  `storyPoints`, `rank` (used only for stable ordering within a row group, not for the bar's
  position).
- `Status.category` — to compute progress (`DONE`-category story points ÷ total story points
  for an epic's descendants).
- `IssueLink` — to draw dependency lines and detect scheduling conflicts (owned by
  [dependencies.md](./dependencies.md)).

```
Epic (Issue, type=EPIC)
 ├─ Story (Issue, type=STORY, parentId=Epic.id)
 │   ├─ Sub-task (Issue, type=SUBTASK, parentId=Story.id)   ← shown collapsed by default
 │   └─ ...
 └─ Story ...
```

### 3.1 Timeline row (derived, not persisted)

The API assembles a flattened, hierarchy-aware response shape per request; this table
describes that response shape, not a table.

| Field | Type | Notes |
|---|---|---|
| `issueId` / `key` | Long / String | The underlying issue |
| `type` | IssueType | `EPIC` \| `STORY` \| `TASK` \| `BUG` \| `SUBTASK` |
| `parentId` | Long, nullable | Drives nesting/indentation |
| `startDate` / `dueDate` | LocalDate, nullable | Bar endpoints. An issue with either field
  `null` renders as an unscheduled row in a separate "Unscheduled" section instead of a bar |
| `progressPercent` | Integer 0–100 | For `EPIC` rows: story-points-done ÷ story-points-total
  of descendants. For leaf rows: 100 if status category is `DONE`, else 0 |
| `statusCategory` | StatusCategory | `TODO` \| `IN_PROGRESS` \| `DONE`, drives bar color |
| `dependencyWarning` | Boolean | `true` if any inbound/outbound link violates the
  scheduling rule in [dependencies.md §5.5](./dependencies.md#5-business-rules) |
| `onCriticalPath` | Boolean | See §5.7 |

## 4. API

All endpoints are under `/api/v1` per [`../architecture.md §3`](../architecture.md).

### 4.1 Fetch the timeline for a project

```http
GET /api/v1/timeline?projectId=3&from=2026-07-01&to=2026-09-30
```

```json
{
  "from": "2026-07-01",
  "to": "2026-09-30",
  "rows": [
    {
      "issueId": 490,
      "key": "FLOW-40",
      "type": "EPIC",
      "summary": "Ship dependency graph & timeline",
      "parentId": null,
      "startDate": "2026-07-01",
      "dueDate": "2026-08-15",
      "progressPercent": 45,
      "statusCategory": "IN_PROGRESS",
      "dependencyWarning": false,
      "onCriticalPath": true
    },
    {
      "issueId": 501,
      "key": "FLOW-42",
      "type": "STORY",
      "summary": "Add drag-and-drop card reordering",
      "parentId": 490,
      "startDate": "2026-07-01",
      "dueDate": "2026-07-17",
      "progressPercent": 100,
      "statusCategory": "DONE",
      "dependencyWarning": false,
      "onCriticalPath": true
    },
    {
      "issueId": 512,
      "key": "FLOW-58",
      "type": "STORY",
      "summary": "Draw dependency lines on the Gantt chart",
      "parentId": 490,
      "startDate": "2026-07-10",
      "dueDate": "2026-07-28",
      "progressPercent": 20,
      "statusCategory": "IN_PROGRESS",
      "dependencyWarning": true,
      "onCriticalPath": true
    }
  ],
  "links": [
    { "id": 803, "sourceIssueId": 501, "targetIssueId": 512, "type": "BLOCKS" }
  ],
  "unscheduled": [
    { "issueId": 520, "key": "FLOW-63", "type": "TASK", "summary": "Add quarter-zoom axis labels" }
  ]
}
```

`links` mirrors [`GET /issues/{id}/links`](./dependencies.md#4-api) but pre-joined across the
whole date range so the client draws connectors without N follow-up requests. `unscheduled`
lists issues in scope that lack a `startDate` or `dueDate`, rendered in a separate panel
below the chart rather than mixed into the dated rows.

### 4.2 Reschedule a bar (drag start/end)

Dragging a bar's body moves both dates by the same offset; dragging an edge changes only
that one date. Both go through the same `PATCH`:

```http
PATCH /api/v1/issues/512
Content-Type: application/json

{ "startDate": "2026-07-08", "dueDate": "2026-07-28" }
```

```json
{
  "id": 512,
  "key": "FLOW-58",
  "startDate": "2026-07-08",
  "dueDate": "2026-07-28",
  "updatedAt": "2026-07-08T15:40:02Z"
}
```

As with [Calendar](./calendar.md), the Timeline UI calls
[`POST /issue-links/schedule-check`](./dependencies.md#4-api) *before* committing a drag so
it can show a confirm dialog when the new dates violate a dependency; the `PATCH` above always
succeeds regardless (scheduling constraints are warnings, never hard validation — see
[dependencies.md §5.4](./dependencies.md#5-business-rules)).

Error — invalid range:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json
```

```json
{
  "type": "https://flowboard.dev/errors/validation-failed",
  "title": "Validation failed",
  "status": 400,
  "detail": "dueDate must not be before startDate.",
  "instance": "/api/v1/issues/512",
  "errors": [
    { "field": "dueDate", "message": "must be on or after startDate" }
  ]
}
```

### 4.3 Critical path

```http
GET /api/v1/timeline/critical-path?projectId=3
```

```json
{
  "projectId": 3,
  "issueKeys": ["FLOW-40", "FLOW-42", "FLOW-58", "FLOW-61"],
  "projectedEndDate": "2026-08-15",
  "totalDurationDays": 45
}
```

### 4.4 Not-found and access errors follow the shared convention

```http
GET /api/v1/timeline?projectId=999
```

```json
{
  "type": "https://flowboard.dev/errors/not-found",
  "title": "Project not found",
  "status": 404,
  "detail": "No project with id 999.",
  "instance": "/api/v1/timeline"
}
```

## 5. Business rules

1. Only `EPIC` and `STORY` issues render as top-level/nested Gantt rows by default;
   `SUBTASK` rows are nested one level deeper under their parent `STORY` and are collapsed
   until the user expands that story's row. `TASK` and `BUG` issues with no `parentId` render
   as flat rows alongside epics.
2. An issue with a `null` `startDate` **or** `null` `dueDate` cannot be drawn as a bar; it is
   returned in the `unscheduled` bucket (§4.1) instead of `rows`.
3. `dueDate` must be on/after `startDate` (enforced by the same validation as
   [task-management.md](./task-management.md), since both fields live on `Issue`).
4. An `EPIC`'s `progressPercent` is computed as
   `sum(storyPoints of DONE-category descendants) / sum(storyPoints of all descendants)`,
   rounded to the nearest integer. Descendants with a `null` `storyPoints` are excluded from
   both the numerator and denominator (they don't count as 0 or skew the percentage).
5. An `EPIC` with zero descendants that have `storyPoints` set shows `progressPercent: 0` and
   a distinct "no estimates" visual treatment rather than a bogus `100%` from a `0/0`.
6. `dependencyWarning` is `true` when the issue participates in at least one `BLOCKED_BY`
   relationship whose blocker's `dueDate` is after this issue's `startDate` (see
   [dependencies.md §5.5](./dependencies.md#5-business-rules)) — computed the same way as
   `POST /issue-links/schedule-check`, just batched for the whole visible range.
7. **Critical path** is defined as the longest chain (by summed duration) through the
   `BLOCKS`/`DEPENDS_ON` graph restricted to issues within the queried project and date
   range. It is a *notion*, not a scheduling constraint — v1 computes and highlights it but
   never uses it to auto-adjust dates (see [dependencies.md §8](./dependencies.md#8-future-enhancements)
   for auto-shifting).
8. Rescheduling a bar (§4.2) is a plain `PATCH /issues/{id}` — the Timeline introduces no new
   write endpoint for dates. Scheduling warnings are advisory only and never block the
   `PATCH`.
9. Zoom level (`weeks` \| `months` \| `quarters`) is a **client-only** concern — it changes
   the pixel-per-day scale and axis tick labels but does not change the `from`/`to` query
   range contract beyond what's needed to keep the visible window populated as the user pans.
10. Moving an `EPIC`'s bar does not cascade date changes to its children; each issue's dates
    are independent fields, and misalignment (a child scheduled outside its epic's range) is
    surfaced as a visual overhang on the row, not blocked.
11. The `links` array in the timeline response includes a link only when **both** endpoints
    fall within the requested `from`/`to` range **or** at least one endpoint is visible and
    the other is in the `unscheduled` bucket (drawn as a line running off the edge of the
    chart) — links between two issues entirely outside the range are omitted.

## 6. Frontend

- **Route:** `/timeline` (project-scoped via a project switcher in the page header, same
  switcher pattern used by `/boards`).
- **Key components** (`frontend/components/timeline/`):
  - `TimelineView` — page shell; owns the `from`/`to` window state and the zoom level, fetches
    via TanStack Query (`useQuery(['timeline', projectId, from, to])`).
  - `TimelineGrid` — the date axis header (ticks adapt to zoom: day labels at `weeks`, week
    labels at `months`, month labels at `quarters`) plus the scrollable row area.
  - `TimelineRow` — one row per issue; renders indentation by hierarchy depth, the `Bar`, and
    an expand/collapse chevron for rows with children.
  - `Bar` — the draggable/resizable rectangle (`@dnd-kit` draggable body + two resize
    handles); fill color by `statusCategory`, progress overlay for `EPIC` rows, dashed red
    outline when `dependencyWarning` is true.
  - `DependencyLine` (shared with [dependencies.md](./dependencies.md)) — SVG connector drawn
    in an overlay `<svg>` positioned above the grid, recomputed on scroll/zoom.
  - `ZoomControl` — segmented control: Weeks / Months / Quarters.
  - `UnscheduledPanel` — collapsible list below the chart for issues lacking dates, each with
    a quick "Set dates" affordance that opens the issue's date fields inline.
  - `CriticalPathToggle` — highlights `onCriticalPath` rows/bars in an accent color and shows
    the `projectedEndDate` in the page header when enabled.
  - `RescheduleConfirmDialog` — shown when a drag's `schedule-check` returns non-empty
    `warnings`; lists the violated dependency and offers "Reschedule anyway" / "Cancel".
- **Interactions:** dragging a bar body updates both dates by the pixel-delta converted to
  days at the current zoom scale; dragging an edge updates one date. Both are optimistic —
  the bar moves immediately, `schedule-check` runs in parallel, and if it returns warnings the
  `RescheduleConfirmDialog` appears before the `PATCH` fires (canceling reverts the bar).
- **Loading state:** row skeletons (shimmer bars at plausible random widths) while the initial
  timeline query is in flight; the axis header renders immediately since it depends only on
  `from`/`to`/zoom, not server data.
- **Empty state:** a project with no dated issues shows a centered illustration + "No
  scheduled issues yet" and a shortcut to open `UnscheduledPanel` if there are undated ones.
- **Error state:** failed fetch renders a full-page error card with retry; a failed `PATCH`
  reschedule reverts the bar to its prior position and shows a toast.

## 7. Testing

### Backend (JUnit 5)

- `TimelineServiceTest` — an epic with 3 story children returns one row for the epic and 3
  nested rows with the epic's `issueId` as `parentId`.
- `TimelineServiceTest` — an issue with `startDate == null` is excluded from `rows` and
  appears in `unscheduled`.
- `TimelineServiceTest` — epic progress: 3 children with story points `[3, 5, 2]`, two of them
  `DONE`-category (`3 + 2 = 5`), yields `progressPercent = 50` (5/10).
- `TimelineServiceTest` — epic progress excludes children with `null` story points from both
  numerator and denominator.
- `TimelineServiceTest` — epic with zero story-pointed children returns `progressPercent = 0`
  without dividing by zero.
- `TimelineServiceTest` — `dependencyWarning` is `true` for an issue whose blocker's
  `dueDate` is after its own `startDate`, and `false` once dates are adjusted to comply.
- `TimelineServiceTest` — `links` omits a link where both endpoints fall outside the
  `from`/`to` window, and includes it when at least one endpoint is inside.
- `CriticalPathServiceTest` — a linear chain A→B→C (via `BLOCKS`) with durations 5/3/7 days
  returns all three keys in order with `totalDurationDays = 15`; a disconnected issue D is
  excluded.
- `IssueControllerTest` (`@WebMvcTest`) — `PATCH /issues/{id}` with `dueDate` before
  `startDate` returns `400` with a `dueDate` field error.

### Frontend (Playwright, `frontend/e2e/timeline.spec.ts`)

- Loads `/timeline` for a seeded project and asserts the epic row renders above its nested
  story rows with visible indentation.
- Asserts a dependency line renders between two bars whose issues have a seeded `BLOCKS`
  link.
- Drags a bar's right edge to extend its `dueDate` and asserts a `PATCH /issues/{id}` request
  fires with the new `dueDate` and the unchanged `startDate`.
- Drags a blocked issue's bar to a start date before its blocker's due date and asserts
  `RescheduleConfirmDialog` appears with the violated dependency named; clicking "Cancel"
  reverts the bar to its original position.
- Switches zoom from Months to Weeks and asserts the axis re-renders day-level ticks and the
  same bars remain positioned at the same underlying dates (pixel offsets recalculated).
- Toggles `CriticalPathToggle` and asserts the seeded critical-path issues gain the highlight
  class and the header shows the projected end date.
- Expands an `UnscheduledPanel` entry and sets its dates inline; asserts it moves into the
  dated rows on next refetch.

## 8. Future enhancements

- Baseline comparison (planned vs. actual dates overlaid on the same bar).
- Auto-shifting successor dates when a blocker's dates change ("push successors" mode),
  jointly tracked with [dependencies.md §8](./dependencies.md#8-future-enhancements).
- Resource/capacity view (workload per assignee overlaid on the timeline).
- Cross-project portfolio timeline (today's `/timeline` is single-project scoped).
- Exporting the Gantt chart as an image/PDF snapshot.
- Milestone markers independent of any single issue's due date.
