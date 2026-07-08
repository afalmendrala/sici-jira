# Calendar

## 1. Overview

The Calendar shows `Issue`s laid out on a familiar month/week grid, bucketed by `dueDate`
(with `startDate` shown as a secondary marker when present). Where [Timeline](./timeline.md)
answers "what's the plan and how do the pieces depend on each other," the Calendar answers
the simpler, higher-frequency question a team asks every day: **"what's due this week, and is
anything overdue?"** It supports the same drag interaction philosophy as the rest of
Flowboard — dragging an issue to a different day is a first-class way to reschedule it,
equivalent to editing the date field directly.

## 2. User stories

- As a **team member**, I want to see a month grid with issues plotted on their due date so
  that I know what's coming up without opening each issue.
- As a **team member**, I want overdue issues to stand out visually so that they don't get
  quietly forgotten.
- As a **team member**, I want to switch to a week view when a month is too coarse for a
  busy sprint.
- As a **team member**, I want to drag an issue card from one day to another to change its
  due date so that rescheduling doesn't require opening a form.
- As a **team lead**, I want to filter the calendar by assignee so that I can see one
  person's workload.
- As a **team lead**, I want to filter by issue type (e.g. bugs only) so that I can spot a
  cluster of bug due-dates before a release.
- As a **Scrum Master**, I want sprint boundaries marked on the calendar so that I can see
  which due dates fall inside vs. outside the current sprint.
- As a **team member**, I want issues with a `startDate` to also show a subtle marker on
  their start day, distinct from the due-date card, so I know when to expect work to begin.

## 3. Domain model

Like the [Timeline](./timeline.md), the Calendar introduces no new persisted entity — it is a
read view over `Issue` (fields `dueDate`, `startDate`, `type`, `assigneeId`, `statusId`,
`sprintId`) and `Sprint` (for boundary markers), both defined in
[`../architecture.md §2`](../architecture.md).

### 3.1 Calendar cell (derived, not persisted)

| Field | Type | Notes |
|---|---|---|
| `date` | LocalDate | The grid cell's date |
| `issues` | Issue summary[] | Issues whose `dueDate == date` |
| `startingIssues` | Issue summary[] | Issues whose `startDate == date` (rendered as a
  smaller secondary marker, distinct from the due-date card) |
| `sprintMarkers` | SprintMarker[] | Zero or more sprints whose `startDate`/`endDate` span
  this date |

### 3.2 Issue summary (embedded in a calendar cell)

| Field | Type | Notes |
|---|---|---|
| `id` / `key` | Long / String | |
| `type` | IssueType | drives the icon |
| `summary` | String | truncated in the compact card |
| `priority` | Priority | drives the small priority icon |
| `assigneeId` | Long, nullable | avatar shown on the card |
| `statusCategory` | StatusCategory | drives card color/opacity |
| `isOverdue` | Boolean | `dueDate < today` **and** `statusCategory != DONE` |

### 3.3 SprintMarker (embedded)

| Field | Type | Notes |
|---|---|---|
| `sprintId` / `name` | Long / String | |
| `boundary` | String | `START` \| `END` \| `SPANNING` — whether this date is the sprint's
  first day, last day, or a day strictly between them |

## 4. API

All endpoints are under `/api/v1` per [`../architecture.md §3`](../architecture.md).

### 4.1 Fetch a month

```http
GET /api/v1/calendar?projectId=3&month=2026-07
```

```json
{
  "month": "2026-07",
  "days": [
    {
      "date": "2026-07-08",
      "issues": [
        {
          "id": 501, "key": "FLOW-42", "type": "STORY", "summary": "Add drag-and-drop card reordering",
          "priority": "HIGH", "assigneeId": 8, "statusCategory": "IN_PROGRESS", "isOverdue": false
        }
      ],
      "startingIssues": [],
      "sprintMarkers": [
        { "sprintId": 14, "name": "Sprint 14", "boundary": "SPANNING" }
      ]
    },
    {
      "date": "2026-07-17",
      "issues": [
        {
          "id": 512, "key": "FLOW-58", "type": "BUG", "summary": "Card ghosting artifact on fast drags",
          "priority": "MEDIUM", "assigneeId": 8, "statusCategory": "IN_PROGRESS", "isOverdue": true
        }
      ],
      "startingIssues": [
        { "id": 520, "key": "FLOW-63", "type": "TASK", "summary": "Add quarter-zoom axis labels",
          "priority": "LOW", "assigneeId": 5, "statusCategory": "TODO", "isOverdue": false }
      ],
      "sprintMarkers": [
        { "sprintId": 14, "name": "Sprint 14", "boundary": "END" }
      ]
    }
  ]
}
```

Empty days (no due/start issues, no sprint boundary) are still present in `days` for a
complete grid — the frontend does not need to backfill missing dates.

### 4.2 Fetch a week

```http
GET /api/v1/calendar?projectId=3&weekOf=2026-07-06
```

Same `days` shape as §4.1, scoped to the 7 dates starting `weekOf` (a Monday).

### 4.3 Filtering

```http
GET /api/v1/calendar?projectId=3&month=2026-07&assigneeId=8&type=BUG
```

Filters are additive query params on the same endpoint; both accept comma-separated values
for multi-select (`type=BUG,TASK`). Response shape is unchanged — days with no matches after
filtering still appear, just with empty `issues`/`startingIssues` arrays.

### 4.4 Drag-to-reschedule

Dragging a due-date card to a new day is a `PATCH` on the issue's `dueDate` (the same
underlying write used by [Timeline](./timeline.md) and
[task-management.md](./task-management.md)):

```http
PATCH /api/v1/issues/512
Content-Type: application/json

{ "dueDate": "2026-07-20" }
```

```json
{
  "id": 512,
  "key": "FLOW-58",
  "dueDate": "2026-07-20",
  "updatedAt": "2026-07-08T16:05:44Z"
}
```

Dragging a *starting-issue* marker instead patches `startDate` the same way. As with
Timeline, the Calendar UI calls
[`POST /issue-links/schedule-check`](./dependencies.md#4-api) before committing the drag so
a due-date change that would violate a dependency shows a confirmation prompt; the `PATCH`
itself always succeeds (see [dependencies.md §5.4](./dependencies.md#5-business-rules)).

Error — invalid date:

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

Error — unknown project:

```json
{
  "type": "https://flowboard.dev/errors/not-found",
  "title": "Project not found",
  "status": 404,
  "detail": "No project with id 999.",
  "instance": "/api/v1/calendar"
}
```

## 5. Business rules

1. An issue appears in `issues` for a day if and only if `dueDate` equals that day; an issue
   with `dueDate == null` never appears on the calendar (it belongs only in the
   [Timeline's](./timeline.md) `unscheduled` bucket or the backlog).
2. `isOverdue` is computed server-side as `dueDate < today AND statusCategory != DONE`, using
   the server's UTC date (per [`../architecture.md §3`](../architecture.md), dates without a
   time component are plain ISO dates, so "today" is the request's date in UTC).
3. An issue with both `startDate` and `dueDate` equal to the same day appears **only** in
   `issues` for that day (the due-date card), not duplicated into `startingIssues` — the
   secondary start marker is only shown when the two dates differ.
4. `sprintMarkers` are computed against `Sprint.startDate`/`endDate` for `ACTIVE` and
   `FUTURE` sprints on boards belonging to the queried project; `CLOSED` sprints are not
   marked (avoids cluttering the calendar with historical boundaries).
5. `month` and `weekOf` are mutually exclusive; supplying both returns `400`. Supplying
   neither defaults to the current month.
6. Filtering by `assigneeId`/`type` never removes a day from the `days` array — it only
   empties that day's `issues`/`startingIssues`, so the grid layout stays stable while
   filters toggle.
7. Drag-to-reschedule is a direct field `PATCH`; it does not go through a workflow
   transition, since due/start dates are plain fields, not status. Rescheduling never fires a
   `WorkflowTransition` validator (see [workflows.md](./workflows.md)), but **does** fire the
   `FIELD_CHANGED` [automation](./automation.md) trigger for the changed field.
8. Rescheduling that violates a dependency's scheduling rule is a warning, never a rejection
   — identical semantics to Timeline (see
   [dependencies.md §5.4–5.5](./dependencies.md#5-business-rules)).
9. Week view always starts on Monday regardless of the server locale, for consistency with
   the [Boards](./boards.md) sprint week conventions.

## 6. Frontend

- **Route:** `/calendar` (project-scoped via the same project switcher pattern as
  `/timeline` and `/boards`).
- **Key components** (`frontend/components/calendar/`):
  - `CalendarView` — page shell; owns `month`/`weekOf` state, the active filters, and the
    view-mode toggle; fetches via TanStack Query (`useQuery(['calendar', projectId, range,
    filters])`).
  - `MonthGrid` / `WeekGrid` — the day-cell layout; `WeekGrid` reuses `DayCell` at a larger
    size to fit more card detail per day.
  - `DayCell` — one date's cell: date number (highlighted if today), overdue count badge if
    any contained issue `isOverdue`, and the stacked `IssueChip`s (with a "+N more" affordance
    beyond a per-cell display cap).
  - `IssueChip` — compact draggable (`@dnd-kit` `useDraggable`) card: type icon, key,
    truncated summary, assignee avatar, red left-border treatment when `isOverdue`.
  - `StartMarkerChip` — smaller, lower-emphasis chip variant for `startingIssues`.
  - `SprintBoundaryBar` — thin colored bar spanning the sprint's date range across the grid,
    with the sprint name on hover.
  - `CalendarFilterBar` — assignee multi-select + issue-type multi-select, mirroring the
    `QuickFilterBar` pattern from [boards.md](./boards.md).
  - `ViewModeToggle` — Month / Week segmented control.
  - `RescheduleConfirmDialog` — shared component with [Timeline](./timeline.md), shown when a
    drag's `schedule-check` returns warnings.
- **Interactions:** each `DayCell` is a `@dnd-kit` `useDroppable` zone; dropping an
  `IssueChip` on a new cell optimistically moves the chip and issues a `PATCH` for the
  corresponding date field, running `schedule-check` first exactly as Timeline does.
- **Loading state:** grid renders immediately (dates are computable client-side) with
  skeleton pulse rectangles in place of `IssueChip`s while data loads.
- **Empty state:** a day with no issues renders as a plain empty cell (no placeholder text —
  a full grid of "No issues" would be noisier than helpful); the whole-calendar empty case
  (zero issues in the entire visible range) shows a small banner: "Nothing scheduled this
  month."
- **Error state:** failed fetch shows a full-page error card with retry; a failed reschedule
  `PATCH` snaps the chip back to its original day and shows a toast.

## 7. Testing

### Backend (JUnit 5)

- `CalendarServiceTest` — an issue with `dueDate` inside the requested month appears in the
  matching day's `issues`; an issue with `dueDate` outside the month is absent.
- `CalendarServiceTest` — `isOverdue` is `true` for a `dueDate` before "today" with a
  non-`DONE` status, and `false` once the status transitions to a `DONE`-category status.
- `CalendarServiceTest` — an issue with `startDate == dueDate` appears once, in `issues`, and
  is absent from `startingIssues` for that day.
- `CalendarServiceTest` — an issue with differing `startDate`/`dueDate` appears in
  `startingIssues` on the start day and `issues` on the due day.
- `CalendarServiceTest` — `sprintMarkers` includes `ACTIVE`/`FUTURE` sprints spanning a date
  and excludes `CLOSED` sprints.
- `CalendarServiceTest` — filtering by `assigneeId` empties `issues` for days with no
  matching assignee while still returning all days in the grid.
- `CalendarControllerTest` (`@WebMvcTest`) — supplying both `month` and `weekOf` returns
  `400`.
- `CalendarControllerTest` — `GET /calendar?projectId=999` returns `404` with the shared
  not-found problem type.
- `IssueControllerTest` — `PATCH /issues/{id}` with only `dueDate` in the body updates that
  field alone and leaves `startDate` untouched.

### Frontend (Playwright, `frontend/e2e/calendar.spec.ts`)

- Loads `/calendar` for a seeded project/month and asserts issues render on their seeded due
  dates.
- Asserts an overdue seeded issue's chip has the overdue visual treatment (red border class).
- Drags an `IssueChip` from one day to another and asserts a `PATCH /issues/{id}` fires with
  the new `dueDate` matching the drop target's date.
- Drags a due date to violate a seeded dependency and asserts `RescheduleConfirmDialog`
  appears before the change is committed.
- Toggles `ViewModeToggle` to Week and asserts the grid narrows to 7 days including the
  originally selected date.
- Applies an assignee filter and asserts chips for other assignees disappear while the grid
  shape (number of day cells) stays the same.
- Asserts a `SprintBoundaryBar` renders across the correct date range for a seeded active
  sprint.

## 8. Future enhancements

- Recurring due dates / repeating issues.
- Drag-to-create (dragging across empty days to create a new issue with those dates).
- Personal "my calendar" view aggregating across projects (v1 is project-scoped only, same as
  Timeline).
- ICS export / external calendar sync.
- Multi-day due-date ranges rendered as a spanning bar (today, only `startDate` gets a
  secondary marker — the due-date card itself is a single-day chip, not a range bar; that's
  the Timeline's job).
