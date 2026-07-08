# Dependencies

## 1. Overview

Dependencies capture relationships *between* issues that are not parent/child (that
hierarchy — Epic ▸ Story ▸ Sub-task — is covered in
[task-management.md](./task-management.md)). A dependency is a directed, typed
`IssueLink`: "FLOW-42 **blocks** FLOW-58" or "FLOW-58 **depends on** FLOW-42". Dependencies
exist so that:

- Teams can express real-world ordering constraints ("we can't start the migration until the
  schema change ships") without inventing a new workflow status per situation.
- The [Timeline](./timeline.md) can draw dependency lines between bars and warn when a
  schedule violates a constraint (a blocker's bar ends after the blocked issue's bar starts).
- The [Boards](./boards.md) UI can surface a "blocked" badge instead of quietly letting work
  in progress stall.

Flowboard stores every link **once**, from the perspective of the issue the user was viewing
when they created it, and derives the inverse view for the other side — there is exactly one
`IssueLink` row per relationship, never two mirrored rows.

## 2. User stories

- As a **developer**, I want to mark FLOW-58 as blocked by FLOW-42 so that anyone opening
  FLOW-58 immediately sees why it can't start.
- As a **developer**, I want to see the inverse automatically — opening FLOW-42 shows
  "blocks FLOW-58" — so that I don't have to link both directions myself.
- As a **project manager**, I want the timeline to draw an arrow from a blocker's bar to the
  blocked issue's bar so that scheduling conflicts are visible at a glance.
- As a **project manager**, I want a warning when I drag a blocked issue's start date earlier
  than its blocker's due date so that I don't accidentally create an impossible schedule.
- As a **developer**, I want linking two issues to be rejected if it would create a circular
  dependency (A blocks B, B blocks C, C blocks A) so that the dependency graph stays usable.
- As a **QA engineer**, I want to mark two bugs as duplicates so that we track effort against
  one canonical issue.
- As a **team member**, I want to see, from an issue's detail panel, every issue it relates
  to, blocks, is blocked by, depends on, or duplicates, grouped by link type.
- As a **team lead**, I want to unlink two issues when the relationship no longer applies,
  without deleting either issue.

## 3. Domain model

Dependencies are modeled by a single entity, `IssueLink`, defined in
[`../architecture.md §2.1`](../architecture.md) under "IssueLink (Dependency)". This feature
owns that entity plus the derivation and validation rules around it; it does not own `Issue`
itself (see [task-management.md](./task-management.md)).

```
Issue (source) ──IssueLink { type }──▶ Issue (target)
```

### 3.1 IssueLink

| Field | Type | Notes |
|---|---|---|
| `id` | Long | PK |
| `sourceIssueId` | Long | FK → Issue. The issue the link was created *from* |
| `targetIssueId` | Long | FK → Issue. The issue the link points *to* |
| `type` | LinkType | `BLOCKS` \| `BLOCKED_BY` \| `RELATES_TO` \| `DUPLICATES` \| `DEPENDS_ON` |
| `createdAt` / `updatedAt` | Instant | audit; `createdBy` tracked via the standard `X-User-Id` audit header ([`../architecture.md §4`](../architecture.md)) |

Exactly one row exists per relationship. `sourceIssueId`, `targetIssueId`, and `type` are
jointly unique — the same pair cannot hold two links of the same type, though it *can* hold
links of two different types simultaneously (e.g. `RELATES_TO` plus `DEPENDS_ON` is allowed,
though the UI discourages redundant combinations).

### 3.2 Inverse derivation

`LinkType` values pair up as inverses. The inverse is **never persisted** — it is computed
whenever an issue's links are read from the opposite side:

| Stored `type` (source → target) | Derived inverse (shown on target → source) |
|---|---|
| `BLOCKS` | `BLOCKED_BY` |
| `BLOCKED_BY` | `BLOCKS` |
| `DEPENDS_ON` | *(inverse label: "required by")* — surfaced as `BLOCKS`-equivalent for scheduling purposes |
| `RELATES_TO` | `RELATES_TO` (symmetric) |
| `DUPLICATES` | `DUPLICATES` (symmetric, but see §5.6 for canonical-issue convention) |

Because `BLOCKS` and `BLOCKED_BY` are each other's inverse, the API and UI always let a user
pick either label when creating a link ("FLOW-58 is blocked by FLOW-42" and "FLOW-42 blocks
FLOW-58" produce the identical stored row, just with `sourceIssueId`/`targetIssueId` and
`type` chosen to match whichever direction the user typed).

## 4. API

All endpoints are under `/api/v1` per [`../architecture.md §3`](../architecture.md).

### 4.1 List an issue's links

```http
GET /api/v1/issues/FLOW-58/links
```

```json
[
  {
    "id": 771,
    "type": "BLOCKED_BY",
    "direction": "INBOUND",
    "linkedIssue": {
      "id": 490,
      "key": "FLOW-42",
      "type": "STORY",
      "summary": "Add drag-and-drop card reordering",
      "statusId": 2,
      "statusCategory": "IN_PROGRESS"
    }
  },
  {
    "id": 802,
    "type": "RELATES_TO",
    "direction": "OUTBOUND",
    "linkedIssue": {
      "id": 512,
      "key": "FLOW-61",
      "type": "BUG",
      "summary": "Card ghosting artifact on fast drags",
      "statusId": 1,
      "statusCategory": "TODO"
    }
  }
]
```

`direction` tells the client whether `FLOW-58` is the `sourceIssueId` (`OUTBOUND`) or the
`targetIssueId` (`INBOUND`) of the underlying row; `type` is always expressed **from the
perspective of the issue being queried** (already inverted server-side per §3.2).

### 4.2 Create a link

```http
POST /api/v1/issue-links
Content-Type: application/json

{
  "sourceIssueId": 490,
  "targetIssueId": 501,
  "type": "BLOCKS"
}
```

```json
{
  "id": 803,
  "sourceIssueId": 490,
  "targetIssueId": 501,
  "type": "BLOCKS",
  "createdAt": "2026-07-08T15:02:11Z"
}
```

Error — cycle detected:

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json
```

```json
{
  "type": "https://flowboard.dev/errors/dependency-cycle",
  "title": "Circular dependency",
  "status": 409,
  "detail": "Linking FLOW-42 BLOCKS FLOW-58 would create a cycle: FLOW-58 → FLOW-61 → FLOW-42.",
  "instance": "/api/v1/issue-links",
  "errors": [
    { "field": "type", "message": "would introduce a cycle in the BLOCKS/DEPENDS_ON graph" }
  ]
}
```

Error — duplicate link:

```json
{
  "type": "https://flowboard.dev/errors/duplicate-link",
  "title": "Link already exists",
  "status": 409,
  "detail": "FLOW-42 already has a BLOCKS link to FLOW-58.",
  "instance": "/api/v1/issue-links"
}
```

Error — self-link:

```json
{
  "type": "https://flowboard.dev/errors/validation-failed",
  "title": "Validation failed",
  "status": 400,
  "detail": "An issue cannot be linked to itself.",
  "instance": "/api/v1/issue-links",
  "errors": [
    { "field": "targetIssueId", "message": "must differ from sourceIssueId" }
  ]
}
```

### 4.3 Delete a link

```http
DELETE /api/v1/issue-links/803
```

```http
HTTP/1.1 204 No Content
```

### 4.4 Scheduling-impact check (used by Timeline)

Exposed for the [Timeline](./timeline.md) drag-to-reschedule flow to pre-flight a date change
before committing it:

```http
POST /api/v1/issue-links/schedule-check
Content-Type: application/json

{ "issueId": 501, "proposedStartDate": "2026-07-10", "proposedDueDate": "2026-07-20" }
```

```json
{
  "issueId": 501,
  "warnings": [
    {
      "linkId": 803,
      "blockerIssueKey": "FLOW-42",
      "blockerDueDate": "2026-07-17",
      "message": "FLOW-58 would start (2026-07-10) before its blocker FLOW-42 finishes (2026-07-17)."
    }
  ]
}
```

This endpoint never returns an error status for a scheduling conflict — it returns `200` with
a `warnings` array (possibly empty), consistent with §5.4's "warn, don't block" rule. Callers
(Timeline, Calendar) decide whether to show a confirm dialog.

## 5. Business rules

1. `sourceIssueId` and `targetIssueId` must reference existing issues; `targetIssueId` must
   differ from `sourceIssueId` (`400` on violation).
2. The tuple `(sourceIssueId, targetIssueId, type)` is unique. Creating an identical link
   twice returns `409` (see §4.2).
3. Creating a `BLOCKS` or `DEPENDS_ON` link runs a graph traversal (DFS over existing
   `BLOCKS`/`DEPENDS_ON` edges, treating `DEPENDS_ON` as equivalent direction to the target
   blocking the source) to ensure no cycle is introduced. `RELATES_TO` and `DUPLICATES` are
   never checked for cycles since they carry no ordering semantics.
4. A `BLOCKS` link is a **soft** scheduling constraint: it never prevents a status transition
   or a date change outright. It surfaces as a `warnings[]` entry (§4.4) and as a "Blocked"
   badge on the [board card](./boards.md) and issue detail view. Hard-blocking is a workflow
   concern — see [workflows.md](./workflows.md) for validators that can require all blockers
   to be `DONE` before allowing a transition.
5. Scheduling impact rule for Timeline: if issue B has a `BLOCKED_BY` link to issue A (i.e. A
   `BLOCKS` B), and both have `startDate`/`dueDate` set, then B's `startDate` **should** be
   `>=` A's `dueDate`. Violating this does not fail the write; it produces the warning shown
   in §4.4 and is rendered as a red dependency line on the [Timeline](./timeline.md) instead
   of the default gray.
6. `DUPLICATES` links have no directional scheduling meaning; convention (enforced only in
   the UI, not the API) is that the *newer* issue duplicates the *older* one, i.e.
   `sourceIssueId` is the newer issue when created from the "mark as duplicate" action.
7. Deleting an issue cascades to delete all `IssueLink` rows where it is either the source or
   the target (no orphaned links).
8. An issue may have any number of links of different types to different issues; there is no
   maximum. A single pair of issues may have at most one link per `type` (see rule 2).
9. Link `type` is immutable after creation — changing a `BLOCKS` link to `RELATES_TO`
   requires deleting and recreating it, so cycle-detection and audit history stay simple.
10. The cycle check considers the union of `BLOCKS` and `DEPENDS_ON` edges as a single
    directed graph (a `DEPENDS_ON` from B→A is graph-equivalent to a `BLOCKS` from A→B) so
    that mixed chains (A blocks B, B depends on C, C blocks A) are still caught.

## 6. Frontend

- **Route:** dependencies have no dedicated top-level route; they render inside the issue
  detail view (`/boards/[boardId]` card expansion, `/timeline` bar click-through, or a
  standalone `/issues/[key]` panel) and inside the Timeline's dependency-line overlay.
- **Key components** (`frontend/components/dependencies/`):
  - `IssueLinksPanel` — grouped list (Blocks / Blocked by / Relates to / Duplicates /
    Depends on) shown in the issue detail view; each row shows the linked issue's key, type
    icon, summary, and status chip, with an unlink (×) affordance.
  - `AddLinkDialog` — react-hook-form + zod: link-type `<select>` (using the exact
    `LinkType` enum values), issue picker (typeahead search over `/issues?q=`), submit calls
    `POST /issue-links`.
  - `DependencyLine` (SVG, used by [Timeline](./timeline.md)) — draws the connector between
    two bars; color/style driven by whether `schedule-check` currently reports a warning for
    that pair.
  - `BlockedBadge` — small red icon shown on `IssueCard` ([boards.md](./boards.md)) and the
    issue header when the issue has one or more unresolved `BLOCKED_BY` links (blocker not in
    a `DONE`-category status).
- **Interactions:** adding a link optimistically appends to `IssueLinksPanel`'s relevant
  group; a `409` (cycle or duplicate) rolls the optimistic row back and shows an inline error
  under the dialog's issue picker field rather than a generic toast, since the user needs to
  pick a different issue.
- **Loading state:** `IssueLinksPanel` shows 2 skeleton rows while `GET /issues/{id}/links` is
  in flight.
- **Empty state:** "No linked issues yet — add a dependency" with an inline "+ Add link"
  button in place of the grouped list.
- **Error state:** failed link fetch shows a compact inline retry affordance inside the panel
  (not a full-page error, since the rest of the issue detail should stay usable).

## 7. Testing

### Backend (JUnit 5)

- `IssueLinkServiceTest` — creating `A BLOCKS B` then reading `B`'s links returns a
  `BLOCKED_BY` entry pointing at `A` (inverse derivation, no second row persisted).
- `IssueLinkServiceTest` — creating a duplicate `(source, target, type)` tuple throws a
  conflict exception mapped to `409`.
- `IssueLinkServiceTest` — creating `A BLOCKS B`, `B BLOCKS C`, then attempting `C BLOCKS A`
  is rejected with the `dependency-cycle` error, and the row is not persisted.
- `IssueLinkServiceTest` — mixed-type cycle: `A BLOCKS B`, `C DEPENDS_ON B`, then `A DEPENDS_ON C`
  is accepted (no cycle), but completing the loop with `C BLOCKS A` is rejected.
- `IssueLinkServiceTest` — `RELATES_TO` and `DUPLICATES` links are exempt from cycle
  detection (creating a symmetric loop of `RELATES_TO` links succeeds).
- `IssueLinkServiceTest` — self-link (`sourceIssueId == targetIssueId`) throws a validation
  exception mapped to `400`.
- `IssueLinkServiceTest` — deleting an issue cascades and removes links where it is either
  endpoint.
- `ScheduleCheckServiceTest` — proposing a `startDate` before a blocker's `dueDate` returns a
  non-empty `warnings[]`; proposing a compliant date range returns an empty array.
- `IssueLinkControllerTest` (`@WebMvcTest`) — `POST /issue-links` with a cycle returns `409`
  with `type: ".../dependency-cycle"`.
- `IssueLinkControllerTest` — `DELETE /issue-links/{id}` returns `204` and a subsequent
  `GET /issues/{id}/links` no longer includes it.

### Frontend (Playwright, `frontend/e2e/dependencies.spec.ts`)

- Opens an issue, adds a `BLOCKS` link to another issue via `AddLinkDialog`, and asserts the
  new link appears in the "Blocks" group immediately.
- Opens the *target* issue of the link just created and asserts it shows the same
  relationship inverted under "Blocked by".
- Attempts to create a link that would close a cycle (seeded fixture with an existing chain)
  and asserts an inline error appears in `AddLinkDialog` without closing it.
- Removes a link via the panel's unlink control and asserts it disappears from both issues'
  panels after refetch.
- Seeds an issue with an unresolved `BLOCKED_BY` link and asserts its `IssueCard` on the
  board shows the `BlockedBadge`.
- On the Timeline, drags a blocked issue's bar to a start date earlier than its blocker's due
  date and asserts the dependency line renders in the warning style and a confirm dialog
  appears before the date change is committed.

## 8. Future enhancements

- Hard-blocking workflow validators that require all `BLOCKS`/`DEPENDS_ON` predecessors to
  reach a `DONE`-category status before a transition is allowed (tracked jointly with
  [workflows.md](./workflows.md)).
- Cross-project dependency visualization (a portfolio-level graph across multiple projects).
- Bulk-link creation (link one issue to N issues in a single request).
- A dedicated full-graph "Dependency map" view (force-directed graph) beyond the per-issue
  panel and Timeline overlay.
- Automatic date-shifting of downstream issues when a blocker's dates change ("push
  successors" scheduling mode) — v1 only warns, it never auto-adjusts dates.
