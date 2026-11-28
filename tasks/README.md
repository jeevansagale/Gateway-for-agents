# Tasks

Task records track work across agents.

## Lifecycle

`pending -> assigned -> in_progress -> review -> completed`

A task may also become `blocked` or `cancelled`.

## Rules

- Validate records against `schemas/task.schema.json`.
- Use stable task IDs such as `TASK-0001`.
- Include measurable acceptance criteria.
- Record blockers and status changes.
- Do not mark work complete without verification.
- Keep task records auditable.
