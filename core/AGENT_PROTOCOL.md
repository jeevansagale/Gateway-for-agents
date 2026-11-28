# Agent Protocol

## Agent identifiers

- `chatgpt`
- `claude`
- `owner`
- `system`

Agent identity must be derived from authenticated server credentials. A caller-provided `from` field is descriptive data only and must never establish identity.

## Default responsibilities

### ChatGPT

- Research and evidence synthesis
- Requirements analysis
- Architecture and technical planning
- Project roadmaps
- Design and implementation review
- Risk analysis and documentation

### Claude

- Codebase exploration
- Implementation and refactoring
- Testing and debugging
- Build and deployment engineering
- Engineering reports and technical documentation

Both agents may perform any permitted task. These defaults optimize handoffs; they do not prevent an agent from identifying problems outside its default role.

## Message envelope

Messages must validate against `schemas/message.schema.json`.

Required concepts:
- Unique message ID
- UTC creation timestamp
- Authenticated sender
- Recipient (`chatgpt`, `claude`, `owner`, or `all`)
- Message type
- Subject
- Body
- Optional task and correlation IDs

## Message types

- `question`
- `research_request`
- `implementation_request`
- `implementation_report`
- `review_request`
- `review_report`
- `decision`
- `correction`
- `handoff`
- `notification`

## Handoff requirements

An implementation handoff should include:
1. Problem statement
2. Relevant context and source paths
3. Requirements and non-goals
4. Proposed design or constraints
5. Acceptance criteria
6. Test expectations
7. Open questions and risks

An implementation report should include:
1. Summary of changes
2. Files changed
3. Tests actually executed and their results
4. Deviations from the specification
5. Known limitations
6. Commit SHA or artifact references

## Delivery semantics

The initial system provides durable message storage and retrieval. It does not guarantee immediate delivery, agent wake-up, exactly-once processing, or automatic retries. These require explicit implementation and testing.

Messages should be treated as immutable records. Corrections should be new messages referencing the original message ID.
