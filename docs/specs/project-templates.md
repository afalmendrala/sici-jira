# Project Templates

## 1. Overview

Project templates let a new project start with a sensible, working configuration instead of
an empty shell: a set of issue types, a pre-built [workflow](./workflows.md) with statuses and
transitions, [board](./boards.md) columns wired to those statuses, and optionally sample
[automation rules](./automation.md) and [forms](./forms.md). Flowboard ships built-in
templates (Scrum, Kanban, Bug Tracking) and lets any project be saved back out as a **custom
template**, so an organization can standardize on its own process and reuse it across future
projects. Templates are the bootstrap mechanism behind `POST /projects` — every project is
created from exactly one template, even if that template is a bare-bones built-in default.

## 2. User stories

- As a **new user**, I want to create a project from a "Scrum" template so I get a working
  board, workflow, and issue types immediately, without configuring anything by hand.
- As a **support team lead**, I want a "Bug Tracking" template with a Kanban board and a
  triage-oriented workflow so a new support project matches how my team already works.
- As a **project admin**, I want to save my current project's configuration as a custom
  template so future projects in my organization start from our proven setup instead of a
  generic default.
- As a **platform admin**, I want built-in templates to be read-only so teams can't
  accidentally corrupt the shared starting points everyone else relies on.
- As a **project admin**, I want to preview a template's workflow and board columns before
  committing to it, so I know what I'm getting before creating the project.
- As a **project admin**, I want a template to optionally seed sample automation rules and an
  intake form, so a new project has more than just an empty board on day one.
- As an **organization owner**, I want to delete a custom template that's no longer relevant
  without affecting projects that were already created from it.

## 3. Domain model

Project templates own `ProjectTemplate`, defined in
[`architecture.md §2.1`](../architecture.md#21-entity-reference). It carries the standard
`id`, `createdAt`, `updatedAt` audit fields. `Project.templateId` (also in `architecture.md
§2.1`) records which template a project was bootstrapped from.

### 3.1 `ProjectTemplate`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `name` | `String` | Required, 1–120 chars |
| `description` | `String`, nullable | Shown in the template picker |
| `projectType` | `ProjectType` | `SCRUM \| KANBAN` — determines whether the bootstrapped project gets Sprint support |
| `configJson` | `JSON` | Full bootstrap payload — see [§3.2](#32-configjson-structure) |
| `builtIn` | `boolean` | `true` for Flowboard-shipped templates (Scrum, Kanban, Bug Tracking) — read-only, see rule 1 |
| `sourceProjectId` | `Long`, nullable | Set when a custom template was created from an existing project via §4.6; `null` for built-ins |
| `createdBy` | `Long`, nullable | FK → `User`. `null` for built-in templates |

### 3.2 `configJson` structure

```json
{
  "issueTypes": ["EPIC", "STORY", "TASK", "BUG", "SUBTASK"],
  "workflow": {
    "name": "Default Scrum Workflow",
    "statuses": [
      { "name": "To Do", "category": "TODO", "orderIndex": 0 },
      { "name": "In Progress", "category": "IN_PROGRESS", "orderIndex": 1 },
      { "name": "In Review", "category": "IN_PROGRESS", "orderIndex": 2 },
      { "name": "Done", "category": "DONE", "orderIndex": 3 }
    ],
    "transitions": [
      { "name": "Start Progress", "fromStatus": "To Do", "toStatus": "In Progress" },
      { "name": "Send for Review", "fromStatus": "In Progress", "toStatus": "In Review" },
      { "name": "Approve", "fromStatus": "In Review", "toStatus": "Done", "requiresApproval": true, "approverRole": "ADMIN" },
      { "name": "Send back", "fromStatus": "In Review", "toStatus": "In Progress" },
      { "name": "Reopen", "fromStatus": null, "toStatus": "To Do" }
    ]
  },
  "board": {
    "type": "SCRUM",
    "columns": [
      { "name": "To Do", "status": "To Do", "orderIndex": 0, "wipLimit": null },
      { "name": "In Progress", "status": "In Progress", "orderIndex": 1, "wipLimit": 5 },
      { "name": "In Review", "status": "In Review", "orderIndex": 2, "wipLimit": 3 },
      { "name": "Done", "status": "Done", "orderIndex": 3, "wipLimit": null }
    ]
  },
  "automationRules": [
    {
      "name": "Auto-assign new bugs to lead",
      "trigger": "ISSUE_CREATED",
      "triggerConfigJson": { "issueTypes": ["BUG"] },
      "conditionsJson": {},
      "actions": [
        { "type": "ASSIGN", "paramsJson": { "assigneeStrategy": "PROJECT_LEAD" }, "orderIndex": 0 }
      ]
    }
  ],
  "forms": [
    {
      "name": "Public Bug Report",
      "targetIssueType": "BUG",
      "accessMode": "ANONYMOUS",
      "fields": [
        { "label": "Title", "type": "TEXT", "required": true, "orderIndex": 0, "mappedIssueField": "summary" },
        { "label": "What happened?", "type": "TEXTAREA", "required": true, "orderIndex": 1, "mappedIssueField": "description" }
      ]
    }
  ]
}
```

`configJson` top-level keys, all required except `automationRules`/`forms` (default `[]`):

| Key | Shape | Consumed by |
|---|---|---|
| `issueTypes` | Array of `IssueType` | Restricts which issue types are selectable in the new project |
| `workflow` | `{ name, statuses[], transitions[] }` | Bootstraps one [`Workflow`](./workflows.md) with `Status` rows and `WorkflowTransition` rows. `statuses[]` entries reference each other in `transitions[]` **by `name`**, resolved to real `id`s at project-creation time |
| `board` | `{ type, columns[] }` | Bootstraps the project's default [`Board`](./boards.md) and its `BoardColumn`s, each `columns[].status` resolved against the newly created `workflow.statuses` |
| `automationRules` | Array shaped like [automation.md §4.2](./automation.md#42-create-a-rule) request bodies (minus `projectId`, injected at creation) | Bootstraps `AutomationRule` + `AutomationAction` rows, disabled-by-default per rule 8 |
| `forms` | Array shaped like [forms.md §4.2](./forms.md#42-create-a-form) request bodies (minus `projectId`) | Bootstraps `Form` + `FormField` rows, unpublished-by-default per rule 8 |

## 4. API

All endpoints are under `/api/v1`. List endpoints return `Page<T>`.

### 4.1 List templates

```http
GET /api/v1/templates?page=0&size=20
```

```json
{
  "content": [
    { "id": 1, "name": "Scrum", "description": "Sprint-based delivery with a backlog, active sprint board, and burndown reporting.", "projectType": "SCRUM", "builtIn": true, "sourceProjectId": null },
    { "id": 2, "name": "Kanban", "description": "Continuous-flow board with WIP limits, no sprints.", "projectType": "KANBAN", "builtIn": true, "sourceProjectId": null },
    { "id": 3, "name": "Bug Tracking", "description": "Triage-first Kanban workflow tuned for inbound bug reports.", "projectType": "KANBAN", "builtIn": true, "sourceProjectId": null },
    { "id": 14, "name": "Platform Team Standard", "description": "Our team's standard Scrum setup with approval gate.", "projectType": "SCRUM", "builtIn": false, "sourceProjectId": 3 }
  ],
  "totalElements": 4,
  "totalPages": 1,
  "number": 0,
  "size": 20
}
```

### 4.2 Get a template (full config, for preview)

```http
GET /api/v1/templates/1
```

Returns the full `ProjectTemplate` including `configJson` as shown in §3.2 — the frontend
template picker uses this to render a read-only preview of the workflow graph and board
columns before the user commits.

### 4.3 Create a project from a template

```http
POST /api/v1/projects
Content-Type: application/json

{
  "key": "FLOW",
  "name": "Flowboard Core",
  "description": "Core platform team project.",
  "leadId": 2,
  "templateId": 1
}
```

`201 Created`, `Location: /api/v1/projects/9`:

```json
{
  "id": 9,
  "key": "FLOW",
  "name": "Flowboard Core",
  "description": "Core platform team project.",
  "type": "SCRUM",
  "leadId": 2,
  "templateId": 1,
  "defaultBoardId": 15,
  "defaultWorkflowId": 22,
  "createdAt": "2026-07-08T14:22:00Z",
  "updatedAt": "2026-07-08T14:22:00Z"
}
```

Creation is synchronous and transactional: workflow, statuses, transitions, board, columns,
and any sample automation rules/forms from `configJson` are all created before the `201`
response is returned.

**Error — unknown `templateId`:**

```json
{
  "type": "https://flowboard.dev/errors/not-found",
  "title": "Not Found",
  "status": 404,
  "detail": "Template 999 does not exist",
  "instance": "/api/v1/projects"
}
```

**Error — `key` collides with an existing project:**

```json
{
  "type": "https://flowboard.dev/errors/validation",
  "title": "Constraint Violation",
  "status": 400,
  "detail": "Project key 'FLOW' is already in use",
  "instance": "/api/v1/projects",
  "errors": [
    { "field": "key", "message": "must be unique" }
  ]
}
```

### 4.4 Preview what a template would create (dry-run, no project created)

```http
POST /api/v1/templates/1/preview
```

```json
{
  "templateId": 1,
  "projectType": "SCRUM",
  "issueTypes": ["EPIC", "STORY", "TASK", "BUG", "SUBTASK"],
  "workflow": { "statusCount": 4, "transitionCount": 5 },
  "board": { "columnCount": 4 },
  "automationRuleCount": 1,
  "formCount": 1
}
```

Used by the frontend template picker to render summary counts without materializing anything.

### 4.5 List built-in vs. custom templates

Built-ins and custom templates share `GET /templates`; the frontend filters client-side on
`builtIn`, or the API accepts a query filter:

```http
GET /api/v1/templates?builtIn=false
```

Returns only organization-created custom templates (excludes Scrum/Kanban/Bug Tracking).

### 4.6 Create a custom template from an existing project

```http
POST /api/v1/templates
Content-Type: application/json

{
  "name": "Platform Team Standard",
  "description": "Our team's standard Scrum setup with approval gate.",
  "sourceProjectId": 3
}
```

`201 Created`. The server introspects project 3's current workflow (statuses + transitions),
default board (columns), and — if `includeAutomation`/`includeForms` flags are passed — its
automation rules and forms, and serializes them into a fresh `configJson`:

```json
{
  "name": "Platform Team Standard",
  "description": "Our team's standard Scrum setup with approval gate.",
  "sourceProjectId": 3
}
```

```http
POST /api/v1/templates
Content-Type: application/json

{
  "name": "Platform Team Standard",
  "description": "Our team's standard Scrum setup with approval gate.",
  "sourceProjectId": 3,
  "includeAutomationRules": true,
  "includeForms": false
}
```

`201 Created`, body is the new `ProjectTemplate` with `builtIn: false`.

**Error — attempting to snapshot a project the user does not administer:**

```json
{
  "type": "https://flowboard.dev/errors/forbidden",
  "title": "Forbidden",
  "status": 403,
  "detail": "Only a project ADMIN can save it as a template",
  "instance": "/api/v1/templates"
}
```

### 4.7 Update a custom template

```http
PUT /api/v1/templates/14
Content-Type: application/json

{ "name": "Platform Team Standard v2", "description": "Adds a QA sign-off step." , "configJson": { "...": "..." } }
```

`200 OK`. Returns `403` on any `builtIn = true` template (see rule 1).

### 4.8 Delete a custom template

```http
DELETE /api/v1/templates/14
```

`204 No Content`. Projects previously created from template 14 are unaffected — deleting a
template never touches `Project.templateId` references or the projects themselves (see rule
6). Returns `403` if `builtIn = true`.

## 5. Business rules

1. **Built-in templates (`builtIn = true`) are immutable and undeletable.** `PUT`/`DELETE` on
   Scrum, Kanban, or Bug Tracking always returns `403`, regardless of the acting user's role —
   they are the shared baseline every organization starts from and must stay stable across
   Flowboard versions.
2. **Every project has exactly one `templateId`**, set once at creation and never changed
   afterward — there is no "re-apply a different template" operation. A project's workflow,
   board, etc. evolve independently of their originating template after bootstrap.
3. **`configJson.workflow.transitions[].fromStatus`/`toStatus` and `board.columns[].status`
   reference statuses by `name`, not `id`**, because the template itself has no live
   `Status` rows — those are only materialized at project-creation time. Bootstrap resolves
   names to freshly created `id`s within the same transaction; a name that doesn't match any
   entry in `workflow.statuses` fails template validation at template-creation/update time
   (`400`), not at project-creation time.
4. **`projectType` on the template determines the bootstrapped project's `type`.** A `SCRUM`
   template always produces a project where `Board.type = SCRUM` (enabling Sprints); a
   `KANBAN` template never creates a `Sprint`-capable board.
5. **Bootstrapping is all-or-nothing.** If any part of `configJson` fails to materialize
   (e.g. an automation action references an invalid `ActionType`), the entire
   `POST /projects` call rolls back — no partially configured project is left behind.
6. **Deleting a `ProjectTemplate` never cascades to projects created from it.** `templateId`
   on those projects becomes a dangling reference, rendered in the UI as "(deleted template)"
   for historical display only — it has no functional effect on the project.
7. **Sample automation rules and forms seeded from a template are created disabled/unpublished
   respectively**, even if the source project (for a custom template) had them
   enabled/published — a new project should not silently start firing automations or
   accepting public form submissions before an admin reviews them. (`AutomationRule.enabled =
   false`, `Form.published = false` on bootstrap, overriding whatever the template snapshot
   captured.)
8. **Creating a custom template snapshots configuration, not live data.** No `Issue`,
   `Sprint`, `Comment`, or `FormSubmission` rows from `sourceProjectId` are copied — only
   structural configuration (issue types, workflow shape, board columns, automation rule/form
   *definitions*).
9. **A custom template's `name` need not be unique** across the organization (unlike
   `Project.key`), but the template picker sorts/groups by `builtIn` first, then
   alphabetically, to keep the three built-ins easy to find.
10. **`includeAutomationRules`/`includeForms` default to `false`** on template creation from a
    project (§4.6) — an admin must opt in, since automation/forms often contain
    project-specific assumptions (specific user ids, project-specific field values) that may
    not generalize.
11. **A project can only be created from a template that exists at creation time**; there is
    no "pending"/async template resolution — `templateId` is validated synchronously before
    any bootstrap work begins (`404` fast-fails per §4.3).

## 6. Frontend

- **Route:** `/projects/new` — template picker + project details form; a custom-template
  creation flow is reachable from `/settings/templates` (organization-level) and from a
  project's settings page ("Save as template" action).
- **Key components** (`frontend/components/project-templates/`):
  - `TemplatePicker` — grid of `TemplateCard`s (built-ins pinned first, then custom
    templates), each showing `name`, `description`, `projectType` badge, and a "Preview"
    link.
  - `TemplatePreviewDialog` — calls `GET /templates/{id}` and renders a read-only summary:
    workflow status chips in order with transition arrows (reusing the graph visualization
    from [workflows.md](./workflows.md#6-frontend)), board columns in order, and counts of
    seeded automation rules/forms.
  - `NewProjectForm` — `key`/`name`/`description`/`leadId` fields (react-hook-form + zod) plus
    the selected `templateId` (carried from `TemplatePicker`); submits `POST /projects`.
  - `SaveAsTemplateDialog` — accessible from an existing project's settings; `name`,
    `description`, and two checkboxes ("Include automation rules", "Include forms") mapping
    to `includeAutomationRules`/`includeForms`.
  - `TemplateManagementTable` (`/settings/templates`, admin-only) — lists custom templates
    with Edit/Delete actions; built-in rows show a "Built-in" badge with disabled actions
    rather than hiding them, so users understand why they can't be edited.
- **Interactions:** selecting a template card in `TemplatePicker` highlights it and enables
  "Continue"; "Preview" opens `TemplatePreviewDialog` without navigating away from the picker.
  `NewProjectForm`'s key field auto-suggests an uppercase key from `name` (e.g. "Flowboard
  Core" → `FLC`) but remains editable.
- **Loading state:** `TemplatePicker` shows skeleton cards while `GET /templates` is pending;
  `TemplatePreviewDialog` shows a skeleton of the workflow graph while `GET /templates/{id}`
  is pending.
- **Empty state:** `/settings/templates` with zero custom templates shows the built-in three
  plus a "No custom templates yet — save a project as a template to get started" hint.
- **Error state:** `POST /projects` failures (invalid `templateId`, duplicate `key`) surface
  as field-level errors on `NewProjectForm` (`key` uniqueness) or a top-of-form banner
  (template no longer exists — prompts the user to re-pick a template, refreshing
  `TemplatePicker`).

## 7. Testing

### Backend (JUnit 5)

- `ProjectTemplateServiceTest`: the three built-in templates (Scrum, Kanban, Bug Tracking)
  exist after Flyway migration/seed and have `builtIn = true`.
- `ProjectTemplateServiceTest`: `PUT`/`DELETE` on a `builtIn = true` template throws, mapped
  to `403`.
- `ProjectTemplateServiceTest`: creating a template whose `configJson.workflow.transitions`
  references a `toStatus` name absent from `workflow.statuses` throws a validation exception.
- `ProjectBootstrapServiceTest`: `POST /projects` with `templateId` referencing the Scrum
  template creates exactly one `Workflow`, the configured `Status` rows with correct
  `category`s, `WorkflowTransition` rows with `fromStatusId` correctly resolved to `null` for
  global transitions, one `Board` with `type = SCRUM`, and matching `BoardColumn` rows each
  pointing at the right `Status.id`.
- `ProjectBootstrapServiceTest`: bootstrapping a template with a seeded `AutomationRule`
  creates it with `enabled = false` regardless of what the template snapshot specified.
- `ProjectBootstrapServiceTest`: bootstrapping a template with a seeded `Form` creates it with
  `published = false`.
- `ProjectBootstrapServiceTest`: a failure partway through bootstrap (e.g. malformed
  automation action) rolls back the entire transaction — no `Project`, `Workflow`, or `Board`
  row is left behind.
- `ProjectTemplateServiceTest` (custom template creation): `POST /templates` with
  `sourceProjectId` and `includeAutomationRules=false` produces a `configJson` with an empty
  `automationRules` array even if the source project has active rules.
- `ProjectTemplateServiceTest`: a non-admin of `sourceProjectId` attempting to create a
  template from it receives `403`.
- `ProjectTemplateControllerTest` (`@WebMvcTest`): `POST /projects` with an unknown
  `templateId` returns `404` before any project row is persisted.
- `ProjectTemplateControllerTest`: `GET /templates?builtIn=false` excludes Scrum/Kanban/Bug
  Tracking from the response.
- Integration test: save an existing project as a custom template → create a new project from
  that custom template → assert the new project's workflow/board structurally matches the
  source project's (same status names/categories, same column count and WIP limits).

### Frontend (Playwright)

- Navigate to `/projects/new` → `TemplatePicker` shows the three built-in templates plus any
  custom templates from the fixture, built-ins listed first.
- Click "Preview" on the Scrum template → `TemplatePreviewDialog` shows 4 statuses and the
  expected transition arrows without navigating away from the picker.
- Select the Kanban template, fill out `NewProjectForm`, submit → redirected to the new
  project's board, which shows the Kanban template's columns.
- Submit `NewProjectForm` with a `key` that collides with an existing project → inline field
  error shown, no navigation occurs.
- From an existing project's settings, open `SaveAsTemplateDialog`, check "Include automation
  rules", save → new entry appears in `/settings/templates` under custom templates.
- On `/settings/templates`, attempt to click Delete on a built-in template row → action is
  disabled with a tooltip explaining built-in templates can't be removed.
- Delete a custom template → confirm it disappears from `TemplatePicker` on a subsequent visit
  to `/projects/new`, while projects previously created from it remain fully functional.

## 8. Future enhancements

- Re-applying a template's workflow/board changes to a project after creation (currently
  strictly a one-time bootstrap, per rule 2).
- Template versioning, so updates to a custom template can optionally be pushed to projects
  created from earlier versions.
- Marketplace/sharing of custom templates across organizations, not just within one.
- Including sample seed data (a few example issues) in `configJson` for onboarding/demo
  purposes, distinct from the structural-only snapshot in rule 8.
- Template categories/tags beyond the flat list, for organizations with many custom templates.
- Partial template application (e.g. "just import the workflow, keep my existing board").
