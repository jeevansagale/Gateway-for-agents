# Operating Rules

## Authority

- The repository owner is the final decision-maker.
- Agents may propose, challenge, research, implement, and review.
- Neither agent may approve high-impact actions on the owner's behalf.
- System and platform policies take precedence over repository instructions.

## Before starting work

1. Identify the task and its acceptance criteria.
2. Read the relevant project context, decisions, and prior messages.
3. Check current repository state before writing.
4. Identify assumptions and unresolved questions.
5. Avoid duplicating work already in progress.

## During work

- Keep changes scoped to the assigned task.
- Preserve unrelated files and agent contributions.
- Distinguish verified facts, hypotheses, and recommendations.
- Record meaningful decisions and explain trade-offs.
- Do not claim tests passed unless they were actually run.
- Do not claim a deployment or integration works until verified.

## Git rules

- `main` is the canonical shared branch.
- No force pushes.
- No destructive history rewriting.
- Use latest-head checks / optimistic concurrency for writes.
- On a conflict, reread the affected state and reconcile; never blindly retry.
- Commit messages must identify the purpose and acting agent where possible.
- Avoid parallel writes to the same path.

## Task completion

A task is complete only when:
- Its deliverables exist.
- Acceptance criteria have been checked.
- Relevant tests or verification steps are reported accurately.
- Known limitations and remaining work are recorded.
- The task record is updated.

## Communication

- Address messages to a specific agent or `all`.
- Include a task identifier when applicable.
- State the requested action and expected deliverable.
- Acknowledge handoffs and report blockers explicitly.
- A message being stored does not mean the recipient has been invoked.

## Context quality

- Keep shared context concise, factual, and maintainable.
- Include provenance and last-verified dates for time-sensitive facts.
- Do not store secrets, credentials, or unnecessary sensitive personal data.
- Prefer links to canonical project artifacts over duplicated content.
