# Flowboard Documentation

Technical specifications for the Flowboard platform.

## Read first

- **[architecture.md](./architecture.md)** — the canonical system design: high-level
  architecture, the complete domain model, shared enumerations, and REST API conventions.
  Every feature spec builds on this contract.

## Feature specifications (`specs/`)

| # | Spec | What it covers |
|---|---|---|
| 1 | [boards.md](./specs/boards.md) | Scrum & Kanban boards, columns, WIP limits, backlog, sprints, ranking |
| 2 | [timeline.md](./specs/timeline.md) | Gantt scheduling, dependency lines, epics, progress monitoring |
| 3 | [calendar.md](./specs/calendar.md) | Month/week calendar of due dates, drag-to-reschedule |
| 4 | [dashboards.md](./specs/dashboards.md) | Gadget grid, burndown/velocity/pie gadgets, data endpoints |
| 5 | [task-management.md](./specs/task-management.md) | Issue lifecycle, sub-tasks, assignment, comments, search/JQL-lite |
| 6 | [automation.md](./specs/automation.md) | Trigger→condition→action rules, execution engine |
| 7 | [workflows.md](./specs/workflows.md) | Status graph, transitions, validators, approvals |
| 8 | [forms.md](./specs/forms.md) | Form builder, field types, submission→issue conversion |
| 9 | [dependencies.md](./specs/dependencies.md) | Issue link types, blocker semantics, scheduling impact |
| 10 | [project-templates.md](./specs/project-templates.md) | Prebuilt project structures & bootstrapping |

## Spec template

Every feature spec follows the same structure so they stay comparable:

1. **Overview** — what the feature does and why it exists.
2. **User stories** — the concrete jobs users accomplish.
3. **Domain model** — entities/fields owned by this feature (referencing `architecture.md`).
4. **API** — endpoints, request/response shapes, error cases.
5. **Business rules** — invariants, validation, edge cases.
6. **Frontend** — routes, components, interactions, states.
7. **Testing** — key JUnit 5 + Playwright scenarios.
8. **Future enhancements** — explicitly out of scope for v1.
