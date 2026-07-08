# Workflows

## 1. Overview

A workflow defines the lifecycle an issue moves through: the set of **statuses** it can be in,
and the **transitions** allowed between them. Every project has exactly one active workflow
per issue's `type` scope (or a single shared workflow across all issue types, depending on
project configuration), and every board column maps to exactly one workflow status. Workflows
are the backbone that boards ([boards.md](./boards.md)), automation
([automation.md](./automation.md)), timeline, and dashboard reporting
([dashboards.md](./dashboards.md)) all read from — they never define their own notion of
"done," they defer to `Status.category`.

Transitions can carry **validators** (hard preconditions that block the transition) and
**approval steps** (a named role must explicitly approve before the transition completes),
giving admins a lightweight way to model real review/sign-off processes without custom code.

## 2. User stories

- As a **workflow admin**, I want to define the statuses an issue can be in (e.g. To Do, In
  Progress, In Review, Done) so the board columns and reports reflect our actual process.
- As a **workflow admin**, I want to restrict which status transitions are allowed (e.g. you
  can't jump straight from "To Do" to "Done") so the team follows the intended process.
- As a **workflow admin**, I want a transition available from any status (e.g. "Cancel" from
  anywhere to "Cancelled") without wiring it from every single status individually.
- As a **release manager**, I want certain transitions (e.g. "In Review → Done") to require
  approval from someone with the `ADMIN` role so nothing ships without sign-off.
- As a **team member**, I want to see only the transitions legally available from an issue's
  current status, so I don't attempt an invalid move.
- As a **project admin**, I want status categories (`TODO`/`IN_PROGRESS`/`DONE`) to drive
  board swimlanes and burndown calculations automatically, without manually tagging every
  status in every report.
- As a **workflow admin**, I want to add a validator to a transition (e.g. "cannot move to
  Done if there are open sub-tasks") so data integrity rules are enforced consistently.
- As a **project admin**, I want to reuse a workflow across similar projects by cloning it
  from a template, so I don't rebuild the same status graph every time.

## 3. Domain model

Workflows own `Workflow`, `Status`, and `WorkflowTransition`, defined in
[`architecture.md §2.1`](../architecture.md#21-entity-reference). All entities carry the
standard `id`, `createdAt`, `updatedAt` audit fields.

### 3.1 `Workflow`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `name` | `String` | Required, 1–120 chars, unique within a project |
| `projectId` | `Long` | FK → `Project` |
| `isDefault` | `boolean` | The workflow new issues use when a project has more than one |

### 3.2 `Status`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `name` | `String` | Required, 1–60 chars, unique within a workflow (e.g. "In Review") |
| `category` | `StatusCategory` | `TODO \| IN_PROGRESS \| DONE` — exact spelling per `architecture.md §2.2`. Drives board columns & reporting |
| `workflowId` | `Long` | FK → `Workflow` |
| `orderIndex` | `int` | Display order in workflow editor and default board column order |

### 3.3 `WorkflowTransition`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `workflowId` | `Long` | FK → `Workflow` |
| `name` | `String` | Required, e.g. "Start Progress", "Send for Review" |
| `fromStatusId` | `Long`, nullable | FK → `Status`. `null` = "from any status" (global transition) |
| `toStatusId` | `Long` | FK → `Status`. Required |
| `requiresApproval` | `boolean` | Default `false`. When `true`, the transition does not complete until approved — see [§5](#5-business-rules) |
| `approverRole` | `UserRole`, nullable | `ADMIN \| MEMBER \| VIEWER`. Required when `requiresApproval = true`; the acting approver must hold this role |
| `validatorsJson` | `JSON`, nullable | Ordered list of precondition checks — see [§3.4](#34-validatorsjson-shape) |

### 3.4 `validatorsJson` shape

```json
[
  { "type": "NO_OPEN_SUBTASKS" },
  { "type": "FIELD_REQUIRED", "field": "resolution" },
  { "type": "FIELD_REQUIRED", "field": "assigneeId" }
]
```

Supported validator `type`s in v1:

| `type` | Checks |
|---|---|
| `NO_OPEN_SUBTASKS` | All child issues (`parentId` = this issue) are in a `DONE`-category status |
| `FIELD_REQUIRED` | The named `Issue` field (per `architecture.md §2.1`) is non-null/non-empty |
| `NO_BLOCKING_LINKS` | No `IssueLink` of `type = BLOCKS` pointing at this issue is still open — see [dependencies.md](./dependencies.md) |

### 3.5 Status graph example

A typical Scrum workflow:

```
        ┌────────────────────────────────────────────┐
        │              (fromStatusId = null)           │
        │                  "Cancel"                     │
        ▼                                              │
┌─────────┐  "Start Progress"  ┌─────────────┐  "Send for Review"  ┌────────────┐  "Approve" (requiresApproval)  ┌──────┐
│  To Do  │ ─────────────────▶ │ In Progress │ ──────────────────▶ │ In Review  │ ───────────────────────────────▶│ Done │
└─────────┘                    └─────────────┘                     └────────────┘                                └──────┘
     ▲                               │                                    │
     └───────────────────────────────┴───────── "Send back" ──────────────┘
```

`Cancel` is modeled as a single `WorkflowTransition` row with `fromStatusId = null,
toStatusId = <Cancelled status id>`, making it selectable from every status without one row
per source status.

## 4. API

All endpoints are under `/api/v1`. List endpoints return `Page<T>`.

### 4.1 List workflows for a project

```http
GET /api/v1/workflows?projectId=3
```

```json
{
  "content": [
    { "id": 5, "name": "Default Scrum Workflow", "projectId": 3, "isDefault": true, "statusCount": 5 }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "number": 0,
  "size": 50
}
```

### 4.2 Get a workflow with statuses and transitions

```http
GET /api/v1/workflows/5
```

```json
{
  "id": 5,
  "name": "Default Scrum Workflow",
  "projectId": 3,
  "isDefault": true,
  "statuses": [
    { "id": 40, "name": "To Do", "category": "TODO", "orderIndex": 0 },
    { "id": 41, "name": "In Progress", "category": "IN_PROGRESS", "orderIndex": 1 },
    { "id": 42, "name": "In Review", "category": "IN_PROGRESS", "orderIndex": 2 },
    { "id": 43, "name": "Done", "category": "DONE", "orderIndex": 3 },
    { "id": 44, "name": "Cancelled", "category": "DONE", "orderIndex": 4 }
  ]
}
```

### 4.3 Create a workflow

```http
POST /api/v1/workflows
Content-Type: application/json

{
  "name": "Bug Triage Workflow",
  "projectId": 3,
  "statuses": [
    { "name": "Reported", "category": "TODO", "orderIndex": 0 },
    { "name": "Investigating", "category": "IN_PROGRESS", "orderIndex": 1 },
    { "name": "Resolved", "category": "DONE", "orderIndex": 2 }
  ]
}
```

`201 Created`, `Location: /api/v1/workflows/6`. New workflows are created with `isDefault =
false` unless the project has no workflows yet.

### 4.4 List transitions for a workflow

```http
GET /api/v1/workflows/5/transitions
```

```json
{
  "content": [
    { "id": 100, "workflowId": 5, "name": "Start Progress", "fromStatusId": 40, "toStatusId": 41, "requiresApproval": false, "approverRole": null, "validatorsJson": null },
    { "id": 101, "workflowId": 5, "name": "Send for Review", "fromStatusId": 41, "toStatusId": 42, "requiresApproval": false, "approverRole": null, "validatorsJson": [{ "type": "NO_OPEN_SUBTASKS" }] },
    { "id": 102, "workflowId": 5, "name": "Approve", "fromStatusId": 42, "toStatusId": 43, "requiresApproval": true, "approverRole": "ADMIN", "validatorsJson": [{ "type": "FIELD_REQUIRED", "field": "resolution" }] },
    { "id": 103, "workflowId": 5, "name": "Send back", "fromStatusId": 42, "toStatusId": 41, "requiresApproval": false, "approverRole": null, "validatorsJson": null },
    { "id": 104, "workflowId": 5, "name": "Cancel", "fromStatusId": null, "toStatusId": 44, "requiresApproval": false, "approverRole": null, "validatorsJson": null }
  ],
  "totalElements": 5,
  "totalPages": 1,
  "number": 0,
  "size": 50
}
```

### 4.5 Add a transition

```http
POST /api/v1/workflows/5/transitions
Content-Type: application/json

{
  "name": "Approve",
  "fromStatusId": 42,
  "toStatusId": 43,
  "requiresApproval": true,
  "approverRole": "ADMIN",
  "validatorsJson": [{ "type": "FIELD_REQUIRED", "field": "resolution" }]
}
```

`201 Created` with the new `WorkflowTransition`.

**Error — `requiresApproval` without `approverRole`:**

```json
{
  "type": "https://flowboard.dev/errors/validation",
  "title": "Constraint Violation",
  "status": 400,
  "detail": "approverRole is required when requiresApproval is true",
  "instance": "/api/v1/workflows/5/transitions",
  "errors": [
    { "field": "approverRole", "message": "must not be null when requiresApproval = true" }
  ]
}
```

### 4.6 Get legal transitions for an issue (its current status)

This is what the frontend's status dropdown / board drag validation calls before showing
available moves.

```http
GET /api/v1/issues/FLOW-42/transitions
```

```json
{
  "content": [
    { "id": 101, "name": "Send for Review", "toStatusId": 42, "toStatusName": "In Review", "requiresApproval": false },
    { "id": 104, "name": "Cancel", "toStatusId": 44, "toStatusName": "Cancelled", "requiresApproval": false }
  ],
  "totalElements": 2,
  "totalPages": 1,
  "number": 0,
  "size": 50
}
```

### 4.7 Execute a transition

Per `architecture.md §3`, status changes always go through the transitions endpoint, never a
raw `PATCH` of `statusId`.

```http
POST /api/v1/issues/FLOW-42/transitions
Content-Type: application/json

{ "transitionId": 102 }
```

`200 OK`, body is the updated `Issue` — **unless** the transition requires approval, in which
case:

```json
{
  "issueKey": "FLOW-42",
  "transitionId": 102,
  "status": "PENDING_APPROVAL",
  "approverRole": "ADMIN",
  "requestedAt": "2026-07-08T14:22:00Z"
}
```

`202 Accepted`. The issue's `statusId` does **not** change yet (see rule 4).

**Error — illegal transition (not in the from-status's outgoing set):**

```json
{
  "type": "https://flowboard.dev/errors/conflict",
  "title": "Illegal Transition",
  "status": 409,
  "detail": "No transition 102 is available from status 'To Do' on issue FLOW-42",
  "instance": "/api/v1/issues/FLOW-42/transitions"
}
```

**Error — validator failed:**

```json
{
  "type": "https://flowboard.dev/errors/conflict",
  "title": "Transition Blocked",
  "status": 409,
  "detail": "Cannot transition to 'In Review': 2 open sub-tasks remain",
  "instance": "/api/v1/issues/FLOW-42/transitions",
  "errors": [
    { "field": "validators", "message": "NO_OPEN_SUBTASKS failed: FLOW-43, FLOW-44 are not Done" }
  ]
}
```

### 4.8 Approve / reject a pending transition

```http
POST /api/v1/issues/FLOW-42/transitions/102/approve
POST /api/v1/issues/FLOW-42/transitions/102/reject
Content-Type: application/json

{ "comment": "Looks good, ship it." }
```

`approve` → `200 OK`, the issue's `statusId` is now updated to `toStatusId`, body is the
updated `Issue`. `reject` → `200 OK`, issue remains at its prior status, and a `Comment` is
recorded with the rejection reason.

**Error — approver lacks the required role:**

```json
{
  "type": "https://flowboard.dev/errors/forbidden",
  "title": "Forbidden",
  "status": 403,
  "detail": "Approving this transition requires role ADMIN; acting user has role MEMBER",
  "instance": "/api/v1/issues/FLOW-42/transitions/102/approve"
}
```

### 4.9 Delete a status / transition

```http
DELETE /api/v1/workflows/5/statuses/42
```

`409 Conflict` if any `BoardColumn` or `Issue` still references the status (see rule 8);
otherwise `204 No Content`.

```http
DELETE /api/v1/workflows/5/transitions/103
```

`204 No Content`.

## 5. Business rules

1. **Every `Status` belongs to exactly one `Workflow`**, and every `Issue.statusId` must
   reference a status in the workflow assigned to its project (or issue-type scope, if the
   project uses per-type workflows).
2. **`fromStatusId = null` means "available from any status"** in the same workflow,
   including the transition's own `toStatusId` (a global transition can be a no-op self-loop,
   e.g. "Reopen" from `Done` back to `Done` is rejected as pointless — `toStatusId` must
   differ from the current status at execution time, `409` otherwise).
3. **The legal transition set for an issue is the union of** transitions where
   `fromStatusId = issue.statusId` **and** transitions where `fromStatusId = null`, minus any
   whose `toStatusId` equals the issue's current status.
4. **`requiresApproval` transitions are two-phase.** `POST .../transitions` with a
   `requiresApproval = true` transition does not change `Issue.statusId`; it creates a pending
   approval request (`202 Accepted`) that only resolves the status change once
   `.../approve` is called by a user whose `role` matches `approverRole`. Rejecting leaves the
   issue at its original status and adds an audit `Comment`.
5. **Validators run before approval gating.** If both a failing validator and
   `requiresApproval = true` apply to the same transition attempt, the validator failure
   (`409 Transition Blocked`) is returned and no approval request is created.
6. **Automation `TRANSITION` actions cannot satisfy approval.** Per
   [automation.md §5](./automation.md#5-business-rules), an automation-triggered transition
   requiring approval always fails with `reason: "Transition requires manual approval"` — it
   never auto-creates or auto-resolves a pending approval.
7. **Status `category` is immutable once statuses are in use on any board column** (i.e. a
   `Status` referenced by a `BoardColumn.statusId`) — changing `TODO` to `DONE` retroactively
   would corrupt historical burndown/velocity data. Uncategorized (unused) statuses may have
   their category changed freely.
8. **A `Status` cannot be deleted while referenced by a `BoardColumn` or any `Issue`.** Admins
   must first migrate the board column / bulk-transition affected issues to another status.
9. **A `Workflow` cannot be deleted while `isDefault = true` for its project and other
   workflows exist that could take over** — deleting the last/default workflow for a project
   is rejected; the project must always have ≥1 workflow.
10. **`orderIndex` on `Status` only affects display ordering** (workflow editor status chips,
    default board column order on creation) — it has no effect on transition legality.
11. **Two `WorkflowTransition` rows with the same `(fromStatusId, toStatusId)` pair are
    allowed** (e.g. "Send back" and "Reject" both go `In Review → In Progress` with different
    names/validators) — transitions are identified by `id`, not by their status pair.
12. **Cloning a workflow** (used by [project-templates.md](./project-templates.md) when
    bootstrapping a project from a template) deep-copies statuses and transitions with new
    ids, preserving `fromStatusId = null` semantics and relative `orderIndex`.

## 6. Frontend

- **Route:** `/settings/workflows` (project-scoped, per the routes list in `CLAUDE.md`) —
  workflow list; `/settings/workflows/[id]` for the graph editor.
- **Key components** (`frontend/components/workflows/`):
  - `WorkflowList` — table of workflows with `isDefault` badge and status/transition counts.
  - `WorkflowGraphEditor` — node-and-edge canvas (statuses as nodes, transitions as directed
    edges) built on top of the existing SVG chart primitives in `components/charts`; supports
    adding a status node, dragging to reposition (visual only, no persisted coordinates in
    v1), and drawing a new transition by dragging from one node to another.
  - `StatusNodeEditor` — side panel form for a status's `name`/`category`.
  - `TransitionEdgeEditor` — side panel form for a transition's `name`, `requiresApproval`
    toggle (reveals `approverRole` select when on), and `ValidatorListEditor`.
  - `ValidatorListEditor` — add/remove/reorder validator entries per §3.4, with a type-specific
    sub-form (e.g. `FIELD_REQUIRED` shows a field picker).
  - `IssueTransitionMenu` — the dropdown on an issue detail view / board card, populated from
    `GET /issues/{key}/transitions`; disables and tooltips a transition if it would fail a
    validator (pre-checked client-side using data already loaded on the issue where possible,
    falling back to server error on submit otherwise).
  - `ApprovalRequestBanner` — shown on an issue detail page when it has a pending approval;
    visible "Approve"/"Reject" buttons only render for users whose role matches
    `approverRole`, otherwise a read-only "Waiting on ADMIN approval" banner is shown.
- **Interactions:** dragging a new edge between two status nodes opens `TransitionEdgeEditor`
  pre-filled with the source/target; a transition dragged from empty canvas space (not from a
  node) creates a global (`fromStatusId = null`) transition.
- **Loading state:** graph editor shows a centered spinner while fetching
  `GET /workflows/{id}` (needs both statuses and transitions before laying out the graph).
- **Empty state:** a brand-new workflow with zero statuses shows "Add your first status" on
  the empty canvas.
- **Error state:** attempting an illegal transition from `IssueTransitionMenu` surfaces the
  `409` `detail` message as a toast; a failed validator's `errors[].message` is shown inline
  under the relevant transition option.

## 7. Testing

### Backend (JUnit 5)

- `WorkflowServiceTest`: creating a project's first workflow forces `isDefault = true`
  regardless of the request payload.
- `WorkflowServiceTest`: deleting the only workflow for a project is rejected.
- `StatusServiceTest`: changing `category` on a status referenced by a `BoardColumn` is
  rejected; on an unreferenced status it succeeds.
- `StatusServiceTest`: deleting a status referenced by an `Issue` returns a domain conflict
  exception mapped to `409`.
- `TransitionResolverTest`: legal-transitions-for-issue query returns the union of
  status-specific and global (`fromStatusId = null`) transitions, excluding any whose
  `toStatusId` equals the current status.
- `TransitionResolverTest`: attempting a transition id not in the resolved legal set throws
  and maps to `409 Illegal Transition`.
- `ValidatorEngineTest` (one per validator type): `NO_OPEN_SUBTASKS` fails when any child
  issue's status category is not `DONE`; `FIELD_REQUIRED` fails on null/blank; `
  NO_BLOCKING_LINKS` fails when an open `BLOCKS` link targets the issue.
- `ApprovalWorkflowTest`: executing a `requiresApproval = true` transition leaves
  `Issue.statusId` unchanged and returns `202`; a subsequent `/approve` by a user with the
  matching role updates `statusId`; `/approve` by a mismatched role returns `403`.
- `ApprovalWorkflowTest`: `/reject` leaves the issue's status unchanged and creates an audit
  `Comment`.
- `ApprovalWorkflowTest`: validator failure takes precedence over approval gating — a
  transition that both requires approval and fails a validator returns `409`, never `202`.
- `WorkflowControllerTest` (`@WebMvcTest`): `POST /workflows/{id}/transitions` with
  `requiresApproval = true` and no `approverRole` returns `400` with a field error.
- Integration test: clone a workflow (as used by project-template bootstrap) → verify new
  `Status`/`WorkflowTransition` rows have fresh ids but identical names, categories, and
  `fromStatusId = null` transitions preserved.

### Frontend (Playwright)

- Open `/settings/workflows/[id]` for a workflow with 5 statuses → graph renders all status
  nodes and transition edges matching the fixture.
- Draw a new transition edge between two existing status nodes → `TransitionEdgeEditor` opens
  pre-filled with source/target; save → new edge persists after reload.
- Toggle `requiresApproval` on in `TransitionEdgeEditor` → `approverRole` select appears and
  is required to save.
- Add a `NO_OPEN_SUBTASKS` validator to a transition via `ValidatorListEditor` → saved
  transition's `validatorsJson` includes it.
- On an issue detail page, open `IssueTransitionMenu` → only legal transitions from the
  mocked `/transitions` response are listed.
- Execute a transition that returns `202` (pending approval) → `ApprovalRequestBanner`
  appears; log in as a user without the `approverRole` → banner shows read-only "Waiting on
  ADMIN approval" with no action buttons.
- As a user with the matching `approverRole`, click "Approve" on `ApprovalRequestBanner` →
  issue status updates and the banner disappears.
- Attempt a transition that returns a `409` validator failure → inline error message matching
  the RFC-7807 `detail` is shown, and the issue's status remains unchanged in the UI.

## 8. Future enhancements

- Persisted node coordinates for `WorkflowGraphEditor` (currently auto-layout on each load).
- Per-issue-type workflows within a single project (issue type → workflow mapping), rather
  than one workflow per project.
- Additional validator types (e.g. `TIME_IN_STATUS_MIN`, `REQUIRE_COMMENT`).
- Multi-step / sequential approval chains (currently a single `approverRole` gate per
  transition, not an ordered chain of approvers).
- Workflow versioning/history so changing a live workflow doesn't silently reinterpret past
  issue transitions.
- Conditional transitions based on `conditionsJson`-style expressions (today, gating is
  binary via validators only), mirroring [automation.md §3.4](./automation.md#34-conditionsjson-shape).
