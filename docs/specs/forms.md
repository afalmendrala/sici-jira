# Forms

## 1. Overview

Forms give a project a standardized intake channel for requests that should become issues —
bug reports, feature requests, IT tickets — without requiring the submitter to understand
issue types, statuses, or the board. A project admin builds a form from a fixed set of field
types, optionally maps each field to a real `Issue` field so submitted data lands in the right
place, and publishes it as a shareable link. Submissions are stored immutably and converted
into an `Issue` of the form's configured `targetIssueType`, which then flows through the
project's normal [workflow](./workflows.md) and appears on its
[board](./boards.md)/[task list](./task-management.md) like any other issue.

Forms can be configured for **anonymous** intake (e.g. a public bug-report link for customers)
or require authentication (e.g. an internal IT request form scoped to workspace members).

## 2. User stories

- As a **project admin**, I want to build a bug-report form with a title, description,
  severity, and steps-to-reproduce field so external reporters can submit consistent,
  structured bug reports.
- As a **project admin**, I want to map form fields to real issue fields (e.g. "Severity" →
  `priority`) so submissions arrive on the board correctly triaged without manual re-entry.
- As a **submitter**, I want clear validation on required fields before I can submit, so I
  don't waste a round trip on an incomplete report.
- As an **anonymous customer**, I want to submit a public bug-report form without creating an
  account, so reporting an issue has zero friction.
- As an **internal employee**, I want an IT-request form that requires me to be logged in, so
  requests are attributable and not spammable.
- As a **project admin**, I want every submission auto-converted into an issue of the right
  type, so I don't have to manually re-key form data into a new issue.
- As a **project admin**, I want to see the raw submission data even after the created issue
  has been edited, so I can audit what was originally reported.
- As a **form builder**, I want to reorder fields and mark some as required, so the form
  matches my team's actual intake process.

## 3. Domain model

Forms own `Form`, `FormField`, and `FormSubmission`, defined in
[`architecture.md §2.1`](../architecture.md#21-entity-reference). All entities carry the
standard `id`, `createdAt`, `updatedAt` audit fields (submissions add `createdAt` only —
they are immutable, see rule 5).

### 3.1 `Form`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `projectId` | `Long` | FK → `Project` |
| `name` | `String` | Required, 1–120 chars |
| `description` | `String`, nullable | Shown at the top of the public form |
| `targetIssueType` | `IssueType` | `EPIC \| STORY \| TASK \| BUG \| SUBTASK` — the issue type created on submission |
| `accessMode` | `String` | `ANONYMOUS \| AUTHENTICATED` — see [§5](#5-business-rules) |
| `published` | `boolean` | Unpublished forms are only reachable by project members in preview mode |
| `submissionCount` | `int` | Denormalized counter, incremented on each submission |

### 3.2 `FormField`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `formId` | `Long` | FK → `Form` |
| `label` | `String` | Required, 1–120 chars, shown to the submitter |
| `type` | `FormFieldType` | `TEXT \| TEXTAREA \| SELECT \| MULTISELECT \| NUMBER \| DATE \| USER \| CHECKBOX` (exact spelling per `architecture.md §2.2`) |
| `required` | `boolean` | Default `false` |
| `orderIndex` | `int` | Display order on the form |
| `optionsJson` | `JSON`, nullable | Required for `SELECT`/`MULTISELECT` — see [§3.3](#33-optionsjson-shape) |
| `mappedIssueField` | `String`, nullable | Name of the `Issue` field this value populates on conversion — see [§3.4](#34-mappedissuefield-values) |
| `helpText` | `String`, nullable | Optional inline guidance shown under the field |

### 3.3 `optionsJson` shape

```json
{ "options": ["Low", "Medium", "High", "Critical"] }
```

Applies only to `SELECT` and `MULTISELECT` fields. `400` validation error if present on any
other `type`, and required (non-empty `options` array) when `type` is `SELECT`/`MULTISELECT`.

### 3.4 `mappedIssueField` values

`mappedIssueField` is `null` (unmapped — stored only in `FormSubmission.dataJson`, shown as
metadata on the created issue) or one of the writable `Issue` fields from
`architecture.md §2.1`:

| `mappedIssueField` | Compatible `FormFieldType`s | Notes |
|---|---|---|
| `summary` | `TEXT` | Every form must map exactly one field here — see rule 1 |
| `description` | `TEXTAREA` | |
| `priority` | `SELECT` | `optionsJson.options` must be a subset of `Priority` enum values |
| `assigneeId` | `USER` | |
| `dueDate` | `DATE` | |
| `storyPoints` | `NUMBER` | |
| `labels` | `MULTISELECT` | Stored as `Issue.labels` |
| *(none)* | any | Unmapped fields are stored only in `dataJson`, appended to the issue description as a "Submission details" block on conversion — see rule 6 |

### 3.5 `FormSubmission`

| Field | Type | Notes |
|---|---|---|
| `id` | `Long` | PK |
| `formId` | `Long` | FK → `Form` |
| `dataJson` | `JSON` | Raw `{ fieldId: value }` map exactly as submitted — immutable |
| `createdIssueId` | `Long` | FK → `Issue` created from this submission |
| `submittedBy` | `Long`, nullable | FK → `User`. `null` when `Form.accessMode = ANONYMOUS` and the submitter is not logged in |
| `createdAt` | `Instant` | Submission timestamp |

## 4. API

All endpoints are under `/api/v1`. List endpoints return `Page<T>`. Submission endpoints are
intentionally reachable without the standard dev `X-User-Id` auth header when
`accessMode = ANONYMOUS` (see [§5](#5-business-rules) and `architecture.md §4`).

### 4.1 List forms for a project

```http
GET /api/v1/forms?projectId=3
```

```json
{
  "content": [
    {
      "id": 8,
      "projectId": 3,
      "name": "Public Bug Report",
      "targetIssueType": "BUG",
      "accessMode": "ANONYMOUS",
      "published": true,
      "submissionCount": 214
    }
  ],
  "totalElements": 2,
  "totalPages": 1,
  "number": 0,
  "size": 50
}
```

### 4.2 Create a form

```http
POST /api/v1/forms
Content-Type: application/json

{
  "projectId": 3,
  "name": "Public Bug Report",
  "description": "Report a problem you've encountered.",
  "targetIssueType": "BUG",
  "accessMode": "ANONYMOUS",
  "fields": [
    { "label": "Title", "type": "TEXT", "required": true, "orderIndex": 0, "mappedIssueField": "summary" },
    { "label": "What happened?", "type": "TEXTAREA", "required": true, "orderIndex": 1, "mappedIssueField": "description" },
    { "label": "Severity", "type": "SELECT", "required": true, "orderIndex": 2, "optionsJson": { "options": ["Low", "Medium", "High", "Critical"] }, "mappedIssueField": "priority" },
    { "label": "Steps to reproduce", "type": "TEXTAREA", "required": false, "orderIndex": 3, "mappedIssueField": null }
  ]
}
```

`201 Created`, `Location: /api/v1/forms/8`, `published: false` by default.

**Error — missing `summary` mapping:**

```json
{
  "type": "https://flowboard.dev/errors/validation",
  "title": "Constraint Violation",
  "status": 400,
  "detail": "Exactly one field must map to mappedIssueField='summary'",
  "instance": "/api/v1/forms",
  "errors": [
    { "field": "fields", "message": "no field maps to 'summary'" }
  ]
}
```

### 4.3 Get a form definition (builder view — includes unmapped/internal detail)

```http
GET /api/v1/forms/8
```

```json
{
  "id": 8,
  "projectId": 3,
  "name": "Public Bug Report",
  "description": "Report a problem you've encountered.",
  "targetIssueType": "BUG",
  "accessMode": "ANONYMOUS",
  "published": true,
  "submissionCount": 214,
  "fields": [
    { "id": 30, "label": "Title", "type": "TEXT", "required": true, "orderIndex": 0, "optionsJson": null, "mappedIssueField": "summary", "helpText": null },
    { "id": 31, "label": "What happened?", "type": "TEXTAREA", "required": true, "orderIndex": 1, "optionsJson": null, "mappedIssueField": "description", "helpText": null },
    { "id": 32, "label": "Severity", "type": "SELECT", "required": true, "orderIndex": 2, "optionsJson": { "options": ["Low", "Medium", "High", "Critical"] }, "mappedIssueField": "priority", "helpText": null },
    { "id": 33, "label": "Steps to reproduce", "type": "TEXTAREA", "required": false, "orderIndex": 3, "optionsJson": null, "mappedIssueField": null, "helpText": "One step per line." }
  ]
}
```

### 4.4 Get the public intake view of a form

A trimmed shape safe to expose to anonymous submitters — no `projectId`, no
`mappedIssueField` internals.

```http
GET /api/v1/forms/8/public
```

```json
{
  "id": 8,
  "name": "Public Bug Report",
  "description": "Report a problem you've encountered.",
  "fields": [
    { "id": 30, "label": "Title", "type": "TEXT", "required": true, "orderIndex": 0 },
    { "id": 31, "label": "What happened?", "type": "TEXTAREA", "required": true, "orderIndex": 1 },
    { "id": 32, "label": "Severity", "type": "SELECT", "required": true, "orderIndex": 2, "options": ["Low", "Medium", "High", "Critical"] },
    { "id": 33, "label": "Steps to reproduce", "type": "TEXTAREA", "required": false, "orderIndex": 3, "helpText": "One step per line." }
  ]
}
```

`404` if `published = false` and the requester is not a project member (unpublished forms are
invisible to the public endpoint; project members preview via §4.3 instead).

### 4.5 Update a form / its fields

```http
PUT /api/v1/forms/8
Content-Type: application/json

{
  "name": "Public Bug Report",
  "description": "Report a problem you've encountered.",
  "targetIssueType": "BUG",
  "accessMode": "ANONYMOUS",
  "fields": [
    { "id": 30, "label": "Title", "type": "TEXT", "required": true, "orderIndex": 0, "mappedIssueField": "summary" },
    { "id": 31, "label": "What happened?", "type": "TEXTAREA", "required": true, "orderIndex": 1, "mappedIssueField": "description" },
    { "id": 32, "label": "Severity", "type": "SELECT", "required": true, "orderIndex": 2, "optionsJson": { "options": ["Low", "Medium", "High", "Critical", "Blocker"] }, "mappedIssueField": "priority" }
  ]
}
```

`200 OK`. Omitting field `id` 33 from the payload deletes it (see rule 10 on submission
history preservation despite field deletion).

### 4.6 Publish / unpublish

```http
POST /api/v1/forms/8/publish
POST /api/v1/forms/8/unpublish
```

Both `200 OK` with the updated `Form`.

### 4.7 Submit the form

```http
POST /api/v1/forms/8/submissions
Content-Type: application/json

{
  "values": {
    "30": "Login button unresponsive on Safari",
    "31": "Clicking Login does nothing on Safari 17.5.",
    "32": "High",
    "33": "1. Open app in Safari\n2. Click Login\n3. Nothing happens"
  }
}
```

`201 Created`:

```json
{
  "id": 512,
  "formId": 8,
  "createdIssueId": 891,
  "createdIssueKey": "FLOW-891",
  "submittedBy": null,
  "createdAt": "2026-07-08T14:22:00Z"
}
```

**Error — required field missing:**

```json
{
  "type": "https://flowboard.dev/errors/validation",
  "title": "Constraint Violation",
  "status": 400,
  "detail": "Field 'Severity' is required",
  "instance": "/api/v1/forms/8/submissions",
  "errors": [
    { "field": "values.32", "message": "must not be blank" }
  ]
}
```

**Error — submitting to an unpublished or authenticated-only form without auth:**

```json
{
  "type": "https://flowboard.dev/errors/forbidden",
  "title": "Forbidden",
  "status": 403,
  "detail": "This form requires authentication",
  "instance": "/api/v1/forms/8/submissions"
}
```

### 4.8 List submissions (project members only)

```http
GET /api/v1/forms/8/submissions?page=0&size=20&sort=createdAt,desc
```

```json
{
  "content": [
    {
      "id": 512,
      "formId": 8,
      "dataJson": {
        "30": "Login button unresponsive on Safari",
        "31": "Clicking Login does nothing on Safari 17.5.",
        "32": "High",
        "33": "1. Open app in Safari\n2. Click Login\n3. Nothing happens"
      },
      "createdIssueId": 891,
      "createdIssueKey": "FLOW-891",
      "submittedBy": null,
      "createdAt": "2026-07-08T14:22:00Z"
    }
  ],
  "totalElements": 214,
  "totalPages": 11,
  "number": 0,
  "size": 20
}
```

### 4.9 Delete a form

```http
DELETE /api/v1/forms/8
```

`204 No Content`. Prior `FormSubmission` rows and the issues they created are **not**
deleted (see rule 9).

## 5. Business rules

1. **Exactly one field must map to `mappedIssueField = "summary"`.** It is the only mapping
   Flowboard requires, because `Issue.summary` is itself required. All other mappings are
   optional. Creating/updating a form without a `summary` mapping is rejected with `400`.
2. **`mappedIssueField` type compatibility is enforced at save time** per the table in §3.4
   (e.g. mapping a `TEXT` field to `priority` is rejected — `priority` requires `SELECT` with
   `optionsJson.options` values that are valid `Priority` enum members).
3. **`optionsJson` is required for `SELECT`/`MULTISELECT` and forbidden for every other
   `type`.** `400` on either violation.
4. **`accessMode = ANONYMOUS` forms accept submissions with no `X-User-Id` auth header**;
   `submittedBy` is recorded `null` unless the submitter happens to be logged in anyway (in
   which case it is still recorded, for continuity). `accessMode = AUTHENTICATED` forms reject
   unauthenticated submissions with `403`.
5. **`FormSubmission.dataJson` is immutable** — there is no update endpoint for a submission.
   Correcting bad data happens on the *created issue*, not the submission record, preserving
   an accurate "what was originally reported" audit trail (user story 7).
6. **Unmapped field values are never silently dropped.** On conversion, all unmapped
   `dataJson` values are appended to the created issue's `description` as a formatted
   "Submission details" block (`**Steps to reproduce:** ...`), so no submitted information is
   lost even without an explicit mapping.
7. **A submission always creates exactly one `Issue`** of `Form.targetIssueType`, in
   `Form.projectId`, at creation (initial) status per that project's default
   [workflow](./workflows.md). There is no "review before create" staging step in v1 —
   submission and issue creation are atomic (see [Future enhancements](#8-future-enhancements)
   for a proposed staging/moderation queue).
8. **`published = false` forms are invisible via the public endpoint** (§4.4 returns `404`)
   but remain submittable/previewable by project members via the authenticated builder view,
   so admins can test before going live.
9. **Deleting a `Form` does not cascade to `FormSubmission` or the issues it created.**
   Submissions become orphaned-but-readable records (their `formId` still resolves, but the UI
   labels the form "deleted"); this preserves audit history and existing issue references.
10. **Deleting a `FormField` does not delete historical `FormSubmission.dataJson` entries**
    that reference the old field id — they simply stop rendering as a named field in new
    submissions and are shown as "(removed field)" with their raw value when viewing old
    submission records.
11. **`submissionCount` is denormalized and updated transactionally with submission
    creation** — it is never independently recomputed from a `COUNT(*)` query.
12. **Reordering fields (`orderIndex`) never changes `id`s**, so existing `dataJson` (keyed by
    field id) remains valid after a form is reordered.
13. **A `CHECKBOX` field's submitted value is a boolean**; when mapped (only unmapped is
    supported today per §3.4, since no core `Issue` field is boolean) it is stored verbatim in
    `dataJson` and surfaced in the "Submission details" block as `Yes`/`No`.

## 6. Frontend

- **Route:** `/forms` — form list for the current project; `/forms/[id]/edit` for the builder;
  the public intake page is served at `/forms/[id]/submit` and works unauthenticated when
  `accessMode = ANONYMOUS`.
- **Key components** (`frontend/components/forms/`):
  - `FormList` — table of forms with `published` toggle, `accessMode` badge, and
    `submissionCount`; row actions Edit / View submissions / Duplicate / Delete.
  - `FormBuilder` — left panel field palette (one entry per `FormFieldType`), center canvas of
    `FormFieldCard`s in `orderIndex` order (drag-to-reorder via `@dnd-kit`), right panel
    `FieldConfigPanel` for the selected field (`label`, `required`, `optionsJson` editor for
    SELECT/MULTISELECT, `mappedIssueField` dropdown restricted to types compatible with the
    field's `type` per §3.4, `helpText`).
  - `FormSettingsPanel` — `name`, `description`, `targetIssueType`, `accessMode` radio,
    publish/unpublish toggle, and a copyable public submission link when published.
  - `PublicFormRenderer` — renders `GET /forms/{id}/public` as a react-hook-form + zod form
    (schema generated client-side from each field's `type`/`required`/`optionsJson`); shown at
    `/forms/[id]/submit`, styled distinctly from the authenticated app chrome (minimal header,
    no navigation) since anonymous users land here directly.
  - `SubmissionTable` — paginated list of `FormSubmission`s with a link to the created issue
    (`createdIssueKey`) and an expandable row showing raw `dataJson`.
- **Interactions:** dragging a field type from the palette onto the canvas appends a new
  `FormFieldCard`; dragging existing cards reorders them and updates `orderIndex` on save;
  selecting `SELECT`/`MULTISELECT` in the palette immediately opens `FieldConfigPanel` focused
  on the options editor since it's required to save.
- **Loading state:** `FormBuilder` shows a skeleton of the canvas while fetching
  `GET /forms/{id}`; `PublicFormRenderer` shows a centered spinner while fetching
  `GET /forms/{id}/public`.
- **Empty state:** a new project's `/forms` shows "No forms yet — build an intake form" CTA
  opening a blank `FormBuilder`. A form with zero submissions shows "No submissions yet" in
  `SubmissionTable`.
- **Error state:** `PublicFormRenderer` for an unpublished/missing form renders a friendly
  "This form is not available" page (mapped from the `404`), not a raw error. Validation
  errors from `POST .../submissions` (§4.7) map field-by-field onto the corresponding
  `FormFieldCard` via the `errors[].field` = `values.<fieldId>` convention.

## 7. Testing

### Backend (JUnit 5)

- `FormServiceTest`: creating a form without a field mapped to `summary` throws a validation
  exception.
- `FormServiceTest`: mapping a `TEXT` field to `mappedIssueField = "priority"` is rejected;
  mapping a `SELECT` field with options `["Low","Medium"]` (valid `Priority` subset) succeeds.
- `FormFieldServiceTest`: creating a `SELECT` field with `optionsJson = null` is rejected;
  creating a `TEXT` field with a non-null `optionsJson` is rejected.
- `FormSubmissionServiceTest`: submitting to an `ANONYMOUS` form with no auth header succeeds
  and records `submittedBy = null`.
- `FormSubmissionServiceTest`: submitting to an `AUTHENTICATED` form with no auth header
  throws, mapped to `403`.
- `FormSubmissionServiceTest`: a required field omitted from `values` throws a validation
  exception naming the field.
- `FormToIssueConverterTest`: mapped fields populate the corresponding `Issue` fields exactly;
  unmapped fields are concatenated into `Issue.description` as a "Submission details" block.
- `FormToIssueConverterTest`: the created issue's initial status is the target project's
  default workflow's `TODO`-category starting status.
- `FormServiceTest`: deleting a form leaves existing `FormSubmission` rows and their
  `createdIssueId` references intact.
- `FormFieldServiceTest`: deleting a field used by historical submissions does not delete or
  corrupt those submissions' `dataJson`.
- `FormControllerTest` (`@WebMvcTest`): `GET /forms/{id}/public` on an unpublished form
  returns `404` for a non-member and `200` for a project member using the builder endpoint
  instead.
- `FormControllerTest`: `POST /forms/{id}/submissions` increments `Form.submissionCount`
  atomically (verified via repository interaction, not a raw count query).
- Integration test: create form with 4 fields → publish → submit via public endpoint → assert
  an `Issue` of `targetIssueType` exists in the target project with mapped fields correct and
  unmapped content present in the description.

### Frontend (Playwright)

- Build a new form in `FormBuilder`: drag a `TEXT` field onto the canvas, set
  `mappedIssueField = summary`, save → form appears in `FormList`.
- Add a `SELECT` field without options and attempt to save → inline validation blocks save
  until at least one option is added.
- Publish a form → copy the public link shown in `FormSettingsPanel` → navigate to it in a
  fresh (unauthenticated) browser context → `PublicFormRenderer` renders and accepts a
  submission.
- Submit a public form missing a required field → inline error appears under that field, no
  network request for `.../submissions` fires until fixed.
- Submit a public form successfully → success confirmation view shown with a reference to the
  created issue key (if the form/project allows the submitter to see it).
- View `SubmissionTable` as a project member → expand a row → raw `dataJson` is visible,
  including a value for a field that was later deleted from the form (shown as "(removed
  field)").
- Unpublish a form → revisit its public link in a fresh context → "This form is not
  available" page is shown instead of the form.
- Set `accessMode = AUTHENTICATED` and attempt to load the public link logged out → redirected
  to login / shown a "sign in required" state instead of the form.

## 8. Future enhancements

- A moderation/staging queue so submissions can be reviewed before converting to an issue,
  instead of the current atomic submit-creates-issue flow.
- File/attachment upload field type.
- Conditional field visibility (show field B only if field A has a given value).
- CAPTCHA / rate limiting for `ANONYMOUS` forms to deter spam submissions.
- Multi-page forms with progress indication.
- Per-submission email confirmation to the submitter (ties into
  [automation.md](./automation.md) `SEND_NOTIFICATION` action once submissions can trigger
  automation rules).
- Form embedding (iframe/widget snippet) for external websites, beyond a bare shareable link.
