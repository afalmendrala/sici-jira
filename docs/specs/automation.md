# Automation

## 1. Overview

Automation lets project admins encode repetitive issue-management work — assigning issues,
transitioning statuses, posting comments, sending notifications — as no-code rules instead of
manual clicks. A rule follows a **trigger → conditions → actions** shape: something happens
(the trigger fires), the rule checks whether the current issue/context satisfies its
conditions, and if so it executes an ordered list of actions. Rules are scoped to a project,
can be enabled/disabled, dry-run tested against a sample issue before going live, and every
execution is recorded in an audit log so admins can debug "why did this issue get
reassigned?" after the fact.

Automation is intentionally declarative and sandboxed: it can only perform the same actions a
user could perform through the UI (transition an issue, set a field, add a comment, etc.), it
cannot call out to arbitrary external code, and it has built-in loop protection so a rule can
never re-trigger itself into an infinite chain.

## 2. User stories

- As a **project admin**, I want a rule that auto-assigns newly created bugs to the project
  lead so triage doesn't require a human to notice new bugs.
- As a **Scrum Master**, I want a rule that posts a comment and notifies the reporter when an
  issue transitions to `Done` so stakeholders get closure without manual follow-up.
- As a **team lead**, I want a rule that flags issues whose due date is approaching and no
  activity has occurred in 3 days, so at-risk work surfaces automatically.
- As a **project admin**, I want to test a rule against a real issue before enabling it, so I
  can verify the conditions and actions behave as expected without affecting live data.
- As a **project admin**, I want an audit log of every rule execution (trigger, conditions
  evaluated, actions taken, success/failure) so I can debug unexpected automation behavior.
- As a **project admin**, I want to disable a misbehaving rule with one click without deleting
  its configuration, so I can fix it later without losing the setup.
- As a **workflow owner**, I want a rule that automatically creates a sub-task checklist when
  an issue of a certain type is created, so standard process steps aren't forgotten.
- As a **platform maintainer**, I want the automation engine to detect and stop rule loops
  (e.g. rule A's action triggers rule B, whose action re-triggers rule A) so a misconfigured
  rule cannot degrade the whole system.

## 3. Domain model

Automation owns `AutomationRule` and `AutomationAction`, defined in
[`architecture.md §2.1`](../architecture.md#21-entity-reference). This spec adds the
supporting `AutomationExecutionLog` entity for auditing, which is specific to this feature and
not yet listed in the canonical model — it follows the same conventions (`Long id`,
`createdAt` audit field).

### 3.1 `AutomationRule`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `projectId` | `Long` | FK → `Project`. Rules are always project-scoped |
| `name` | `String` | Required, 1–120 chars |
| `enabled` | `boolean` | Default `true` on create |
| `trigger` | `AutomationTrigger` | `ISSUE_CREATED \| ISSUE_UPDATED \| ISSUE_TRANSITIONED \| FIELD_CHANGED \| SCHEDULED \| DUE_DATE_APPROACHING` (exact spelling per `architecture.md §2.2`) |
| `triggerConfigJson` | `JSON` | Trigger-specific parameters — see [§3.3](#33-triggerconfigjson-by-trigger) |
| `conditionsJson` | `JSON` | Boolean expression tree evaluated against the triggering issue — see [§3.4](#34-conditionsjson-shape) |
| `orderIndex` | `int` | Execution order when multiple rules share a trigger on the same project |
| `createdAt` / `updatedAt` | `Instant` | Standard audit fields |
| `createdBy` | `Long` | FK → `User`, attributed per `architecture.md §4` auth conventions |

### 3.2 `AutomationAction`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `ruleId` | `Long` | FK → `AutomationRule` |
| `type` | `ActionType` | `ASSIGN \| TRANSITION \| ADD_COMMENT \| SET_FIELD \| SEND_NOTIFICATION \| CREATE_SUBTASK \| LINK_ISSUE` |
| `paramsJson` | `JSON` | Action-specific parameters — see [§3.5](#35-paramsjson-by-action-type) |
| `orderIndex` | `int` | Actions execute in ascending `orderIndex`; a later action can act on the result of an earlier one within the same run |

### 3.3 `triggerConfigJson` by trigger

| Trigger | `triggerConfigJson` shape | Fires when |
|---|---|---|
| `ISSUE_CREATED` | `{}` or `{ "issueTypes": ["BUG"] }` | A new issue is created (optionally restricted to given `IssueType`s) |
| `ISSUE_UPDATED` | `{}` | Any field on an issue is saved (excluding pure status transitions, which use `ISSUE_TRANSITIONED`) |
| `ISSUE_TRANSITIONED` | `{ "toStatusId": 9 }` or `{ "toCategory": "DONE" }` | An issue's status changes, optionally filtered to a specific target status or status category |
| `FIELD_CHANGED` | `{ "field": "priority" }` | A specific issue field's value changes; `field` is one of the `Issue` field names in `architecture.md §2.1` |
| `SCHEDULED` | `{ "cron": "0 9 * * MON" }` | A cron expression fires (project-local timezone); evaluates against all open issues in the project |
| `DUE_DATE_APPROACHING` | `{ "daysBefore": 2 }` | Nightly scan finds an issue whose `dueDate` is exactly `daysBefore` days away and not yet `DONE` |

### 3.4 `conditionsJson` shape

A condition tree of `ALL`/`ANY` groups over leaf comparisons. An empty object `{}` means "no
conditions — always match."

```json
{
  "all": [
    { "field": "issueType", "op": "EQUALS", "value": "BUG" },
    { "field": "priority", "op": "IN", "value": ["HIGHEST", "HIGH"] },
    {
      "any": [
        { "field": "assigneeId", "op": "IS_EMPTY" },
        { "field": "labels", "op": "CONTAINS", "value": "needs-triage" }
      ]
    }
  ]
}
```

Supported operators: `EQUALS`, `NOT_EQUALS`, `IN`, `NOT_IN`, `IS_EMPTY`, `IS_NOT_EMPTY`,
`CONTAINS` (labels/text fields), `GREATER_THAN`, `LESS_THAN` (numeric/date fields, e.g.
`storyPoints`, `dueDate`). `field` values are `Issue` field names from `architecture.md §2.1`.

### 3.5 `paramsJson` by action type

| Action | `paramsJson` shape | Effect |
|---|---|---|
| `ASSIGN` | `{ "assigneeId": 4 }` or `{ "assigneeStrategy": "REPORTER" \| "PROJECT_LEAD" \| "UNASSIGN" }` | Sets `Issue.assigneeId` |
| `TRANSITION` | `{ "toStatusId": 12 }` | Executes `POST /issues/{id}/transitions` internally — must be a legal `WorkflowTransition` per [workflows.md](./workflows.md); illegal transitions fail the action (see rule 6) |
| `ADD_COMMENT` | `{ "body": "Auto-closed after 30 days of inactivity.", "authorMode": "AUTOMATION_USER" }` | Creates a `Comment` attributed to a system "Automation" user |
| `SET_FIELD` | `{ "field": "priority", "value": "HIGH" }` | Sets any writable `Issue` field |
| `SEND_NOTIFICATION` | `{ "recipients": ["ASSIGNEE", "REPORTER"], "message": "Issue {{key}} is due in 2 days." }` | Queues an in-app/email notification; supports `{{field}}` templating over the triggering issue |
| `CREATE_SUBTASK` | `{ "summary": "QA verification", "issueType": "SUBTASK", "assigneeId": null }` | Creates a child `Issue` with `parentId` = triggering issue |
| `LINK_ISSUE` | `{ "targetIssueKey": "FLOW-10", "linkType": "RELATES_TO" }` | Creates an `IssueLink` per [dependencies.md](./dependencies.md) |

### 3.6 `AutomationExecutionLog`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `ruleId` | `Long` | FK → `AutomationRule` |
| `issueId` | `Long`, nullable | The issue that triggered/was acted on (`null` for pure `SCHEDULED` runs with no matching issue) |
| `triggeredAt` | `Instant` | When the trigger fired |
| `conditionsMatched` | `boolean` | Whether `conditionsJson` evaluated true |
| `status` | `String` | `SUCCESS \| PARTIAL_FAILURE \| FAILED \| SKIPPED_LOOP_GUARD` |
| `actionResultsJson` | `JSON` | Per-action outcome: `[{ "actionId": 1, "type": "TRANSITION", "outcome": "SUCCESS" }, ...]` |
| `errorDetail` | `String`, nullable | Populated when `status != SUCCESS` |

## 4. API

All endpoints are under `/api/v1`. List endpoints return `Page<T>`.

### 4.1 List rules for a project

```http
GET /api/v1/automation-rules?projectId=3&page=0&size=50
```

```json
{
  "content": [
    {
      "id": 21,
      "projectId": 3,
      "name": "Auto-assign new bugs to lead",
      "enabled": true,
      "trigger": "ISSUE_CREATED",
      "orderIndex": 0,
      "actionCount": 1,
      "createdAt": "2026-05-10T08:00:00Z",
      "updatedAt": "2026-05-10T08:00:00Z"
    }
  ],
  "totalElements": 4,
  "totalPages": 1,
  "number": 0,
  "size": 50
}
```

### 4.2 Create a rule

```http
POST /api/v1/automation-rules
Content-Type: application/json

{
  "projectId": 3,
  "name": "Auto-assign new bugs to lead",
  "trigger": "ISSUE_CREATED",
  "triggerConfigJson": { "issueTypes": ["BUG"] },
  "conditionsJson": {},
  "actions": [
    { "type": "ASSIGN", "paramsJson": { "assigneeStrategy": "PROJECT_LEAD" }, "orderIndex": 0 }
  ]
}
```

`201 Created`, `Location: /api/v1/automation-rules/21`, body is the created rule with nested
`actions`.

**Error — malformed conditionsJson:**

```json
{
  "type": "https://flowboard.dev/errors/validation",
  "title": "Constraint Violation",
  "status": 400,
  "detail": "conditionsJson references unknown field 'assigneename'",
  "instance": "/api/v1/automation-rules",
  "errors": [
    { "field": "conditionsJson", "message": "unknown issue field 'assigneename'" }
  ]
}
```

### 4.3 Get a rule

```http
GET /api/v1/automation-rules/21
```

```json
{
  "id": 21,
  "projectId": 3,
  "name": "Auto-assign new bugs to lead",
  "enabled": true,
  "trigger": "ISSUE_CREATED",
  "triggerConfigJson": { "issueTypes": ["BUG"] },
  "conditionsJson": {},
  "orderIndex": 0,
  "actions": [
    { "id": 30, "type": "ASSIGN", "paramsJson": { "assigneeStrategy": "PROJECT_LEAD" }, "orderIndex": 0 }
  ],
  "createdAt": "2026-05-10T08:00:00Z",
  "updatedAt": "2026-05-10T08:00:00Z",
  "createdBy": 2
}
```

### 4.4 Update a rule (full replace)

```http
PUT /api/v1/automation-rules/21
Content-Type: application/json

{
  "name": "Auto-assign new bugs to lead",
  "trigger": "ISSUE_CREATED",
  "triggerConfigJson": { "issueTypes": ["BUG", "TASK"] },
  "conditionsJson": {},
  "actions": [
    { "type": "ASSIGN", "paramsJson": { "assigneeStrategy": "PROJECT_LEAD" }, "orderIndex": 0 },
    { "type": "ADD_COMMENT", "paramsJson": { "body": "Auto-triaged by automation." }, "orderIndex": 1 }
  ]
}
```

`200 OK` with the updated rule. Replacing `actions` fully replaces the prior action list
(actions have no independent lifecycle outside their rule).

### 4.5 Enable / disable

```http
POST /api/v1/automation-rules/21/enable
POST /api/v1/automation-rules/21/disable
```

Both return `200 OK` with the updated rule (`enabled: true`/`false`). Disabling does not
delete `AutomationExecutionLog` history.

### 4.6 Dry-run / test a rule

Executes the rule's condition evaluation and simulates its actions against a real issue
**without persisting any changes** — no field writes, no comments, no notifications sent.

```http
POST /api/v1/automation-rules/21/test
Content-Type: application/json

{ "issueId": 108 }
```

```json
{
  "ruleId": 21,
  "issueId": 108,
  "issueKey": "FLOW-108",
  "conditionsMatched": true,
  "conditionEvaluation": [
    { "field": "issueType", "op": "EQUALS", "value": "BUG", "actual": "BUG", "result": true }
  ],
  "simulatedActions": [
    {
      "type": "ASSIGN",
      "paramsJson": { "assigneeStrategy": "PROJECT_LEAD" },
      "wouldSet": { "assigneeId": 2 },
      "dryRun": true
    }
  ]
}
```

**Error — issue not in rule's project:**

```json
{
  "type": "https://flowboard.dev/errors/validation",
  "title": "Constraint Violation",
  "status": 400,
  "detail": "Issue FLOW-108 does not belong to project 3 owning rule 21",
  "instance": "/api/v1/automation-rules/21/test"
}
```

### 4.7 Execution / audit log

```http
GET /api/v1/automation-rules/21/executions?page=0&size=20&sort=triggeredAt,desc
```

```json
{
  "content": [
    {
      "id": 501,
      "ruleId": 21,
      "issueId": 108,
      "issueKey": "FLOW-108",
      "triggeredAt": "2026-07-08T10:03:11Z",
      "conditionsMatched": true,
      "status": "SUCCESS",
      "actionResultsJson": [
        { "actionId": 30, "type": "ASSIGN", "outcome": "SUCCESS" }
      ],
      "errorDetail": null
    },
    {
      "id": 498,
      "ruleId": 21,
      "issueId": 104,
      "issueKey": "FLOW-104",
      "triggeredAt": "2026-07-07T09:15:02Z",
      "conditionsMatched": true,
      "status": "FAILED",
      "actionResultsJson": [
        { "actionId": 31, "type": "TRANSITION", "outcome": "FAILED", "reason": "No transition from 'Done' to 'In Review'" }
      ],
      "errorDetail": "Illegal workflow transition"
    }
  ],
  "totalElements": 57,
  "totalPages": 3,
  "number": 0,
  "size": 20
}
```

### 4.8 Delete a rule

```http
DELETE /api/v1/automation-rules/21
```

`204 No Content`. `AutomationExecutionLog` rows for the rule are retained for audit purposes
(soft reference; `ruleId` becomes an orphan reference rendered as "deleted rule" in the UI).

## 5. Business rules

1. **Rules are project-scoped and only fire for issues in their own project.** A rule with
   `projectId = 3` never evaluates against issues from project 5, even under `SCHEDULED`.
2. **Disabled rules never evaluate conditions or execute actions**, but existing
   `AutomationExecutionLog` history is preserved and remains queryable.
3. **`conditionsJson = {}` always matches.** A rule with no conditions runs its actions on
   every trigger firing that reaches it (still subject to `triggerConfigJson` filters).
4. **Actions execute in `orderIndex` order, sequentially, within one transaction per issue.**
   If action 2 depends on a field action 1 set (e.g. `SET_FIELD` priority, then `ADD_COMMENT`
   referencing the new priority via templating), it sees the post-action-1 state.
5. **Partial failure does not roll back prior successful actions.** If action 2 of 3 fails
   (e.g. `TRANSITION` to an illegal status), actions 1's effects persist, action 2 is recorded
   `FAILED`, and action 3 is still attempted. The execution log status is `PARTIAL_FAILURE`.
6. **`TRANSITION` actions are validated against the issue's `Workflow` exactly like a manual
   transition** (see [workflows.md §5](./workflows.md#5-business-rules)) — including
   `requiresApproval` transitions, which automation cannot satisfy and always fails with
   `reason: "Transition requires manual approval"`.
7. **Loop protection.** Every `AutomationRule` execution carries a causation chain (the
   originating trigger event and every rule id it has passed through). If executing rule A's
   action would re-trigger rule B, and B is already present in A's causation chain (direct or
   transitive), the second firing is recorded as `status = SKIPPED_LOOP_GUARD` and no actions
   run. Additionally, a hard cap of **5 chained rule firings** per originating event applies
   regardless of distinct rule ids involved, to bound pathological fan-out.
8. **`SCHEDULED` and `DUE_DATE_APPROACHING` triggers run at most once per matching issue per
   evaluation window** (once per day for `DUE_DATE_APPROACHING`, once per cron firing for
   `SCHEDULED`) — they do not re-fire for an issue that hasn't changed since the last run.
9. **Dry-run (`/test`) never writes data.** No `Comment`, field mutation, notification,
   sub-task, or `IssueLink` is persisted; no `AutomationExecutionLog` row is created for a
   test run.
10. **`orderIndex` on rules determines execution order among rules sharing the same trigger
    on the same project**, ascending. This matters when two rules could both act on the same
    `ISSUE_CREATED` event (e.g. one assigns, a later one comments referencing the assignee).
11. **Automation-attributed writes are recorded with a system "Automation" actor**, distinct
    from any human `User`, so audit trails and `RECENT_ACTIVITY` dashboard gadgets can
    distinguish automated changes (see [dashboards.md](./dashboards.md)).
12. **Deleting a rule does not retroactively undo past actions**, and history in
    `AutomationExecutionLog` is retained indefinitely (subject to future archival policy).

## 6. Frontend

- **Route:** `/settings/automation` (project-scoped, matches the routes list in `CLAUDE.md`) —
  rule list for the current project; `/settings/automation/[ruleId]` for the rule builder.
- **Key components** (`frontend/components/automation/`):
  - `RuleList` — table of rules with `enabled` toggle, trigger badge, last-execution status
    chip, and row actions (Edit, Duplicate, Delete).
  - `RuleBuilder` — three-panel wizard: **Trigger** (dropdown + `triggerConfigJson` form) →
    **Conditions** (`ConditionTreeEditor`, visually nesting `ALL`/`ANY` groups) → **Actions**
    (`ActionListEditor`, drag-to-reorder list of `ActionCard`s, one per `ActionType`).
  - `ConditionTreeEditor` — recursive component rendering condition groups; "+ Add condition"
    / "+ Add group" buttons; field/operator/value pickers driven by the `Issue` field's type
    (enum fields get a select, dates get a date picker, etc.).
  - `ActionCard` — type-specific form per `paramsJson` shape in §3.5 (e.g. `TRANSITION` shows
    a status picker restricted to the project's workflow).
  - `RuleTestPanel` — issue picker (autocomplete by key/summary) + "Run test" button that
    calls `/test` and renders `conditionEvaluation` and `simulatedActions` results inline,
    clearly labeled "Dry run — no changes were made."
  - `ExecutionLogTable` — paginated table of `AutomationExecutionLog`, filterable by
    `status`, with an expandable row showing `actionResultsJson` detail.
- **Interactions:** toggling `enabled` is optimistic (instant UI flip, rollback on API error
  toast). Saving the builder validates client-side with zod (mirroring §3.3–§3.5 shapes)
  before `PUT`/`POST`. The condition/action forms disable "Save" until the JSON is valid.
- **Loading state:** rule list and execution log show skeleton rows while fetching.
- **Empty state:** no rules yet → "No automation rules for this project" with a "Create your
  first rule" CTA that opens `RuleBuilder` pre-seeded with `trigger: ISSUE_CREATED`.
- **Error state:** `/test` failures (e.g. issue not in project) render inline in
  `RuleTestPanel`; execution-log fetch failures show a retry banner above the table.

## 7. Testing

### Backend (JUnit 5)

- `AutomationRuleServiceTest`: creating a rule with `conditionsJson` referencing an unknown
  `Issue` field throws a validation exception.
- `AutomationRuleServiceTest`: disabling a rule prevents `ConditionEvaluator` from being
  invoked on subsequent matching triggers.
- `ConditionEvaluatorTest`: `ALL` group requires every leaf true; `ANY` group requires at
  least one; nested groups evaluate recursively; `IS_EMPTY`/`IS_NOT_EMPTY` handle `null` vs.
  populated `assigneeId` correctly.
- `AutomationActionExecutorTest` (one per `ActionType`):
  - `ASSIGN` with `assigneeStrategy: PROJECT_LEAD` resolves to the project's current
    `leadId` at execution time (not cached from rule creation).
  - `TRANSITION` to a status with `requiresApproval = true` fails with the documented
    `reason` and does not change `Issue.statusId`.
  - `CREATE_SUBTASK` sets `parentId` to the triggering issue and inherits `projectId`.
  - `SET_FIELD` rejects an unwritable field (e.g. `key`) at execution time.
- `AutomationEngineTest` (loop protection): rule A (trigger `ISSUE_UPDATED`) sets a field that
  satisfies rule B's trigger; rule B's action re-satisfies rule A's trigger → second firing of
  rule A is recorded `SKIPPED_LOOP_GUARD` and its actions do not execute.
- `AutomationEngineTest`: causation chain of 6 distinct rules is capped at 5 firings; the 6th
  is skipped regardless of whether it repeats an earlier rule id.
- `AutomationEngineTest`: action 2 of 3 fails → action 3 still executes, action 1's effect is
  retained, execution log `status = PARTIAL_FAILURE`.
- `AutomationRuleControllerTest` (`@WebMvcTest`): `POST /automation-rules/{id}/test` never
  results in a persisted `Comment`/field change/`AutomationExecutionLog` row (verified via
  repository mock `verify(..., never())`).
- `AutomationRuleControllerTest`: `GET /automation-rules/{id}/executions` supports
  `sort=triggeredAt,desc` and returns the standard `Page<T>` envelope.
- Integration test: create rule with `ISSUE_CREATED` trigger + `ASSIGN` action → create a
  matching issue via the issues API → assert the issue's `assigneeId` was set and an
  `AutomationExecutionLog` row with `status = SUCCESS` exists.

### Frontend (Playwright)

- Navigate to `/settings/automation` with no rules → empty state with "Create your first
  rule" CTA is visible.
- Build a rule: select trigger `ISSUE_CREATED`, add a condition (`issueType EQUALS BUG`), add
  an `ASSIGN` action, save → new rule appears in `RuleList` with correct trigger badge.
- Toggle a rule's `enabled` switch → optimistic UI update, then reflects the server response;
  simulate a `500` response and verify the toggle rolls back with an error toast.
- Open `RuleTestPanel`, pick an issue, click "Run test" → mocked `/test` response renders
  `conditionEvaluation` rows and a "Dry run — no changes were made" banner.
- Add a second condition inside a nested `ANY` group using `ConditionTreeEditor` → verify the
  resulting `conditionsJson` payload sent on save matches the expected nested shape.
- Reorder two actions via drag in `ActionListEditor` → verify the saved payload's
  `orderIndex` values reflect the new order.
- Open `ExecutionLogTable`, filter by `status=FAILED` → only failed rows shown; expand a row →
  `actionResultsJson` detail is visible with the failure `reason`.
- Delete a rule via row action with confirmation dialog → rule removed from `RuleList`.

## 8. Future enhancements

- Cross-project automation rules (currently strictly project-scoped).
- Webhook/`SEND_NOTIFICATION` delivery to external systems (Slack, email templates beyond
  the built-in in-app notification).
- A visual rule-dependency graph showing which rules can trigger which others, to proactively
  surface potential loops before they occur at runtime.
- Time-window throttling per rule (e.g. "run at most once per issue per hour") beyond the
  fixed daily/cron cadence of `SCHEDULED`/`DUE_DATE_APPROACHING`.
- Rule templates/marketplace for common automations, seeded from
  [project-templates.md](./project-templates.md).
- Bulk enable/disable and bulk-copy rules across projects.
