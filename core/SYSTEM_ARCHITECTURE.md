# System Architecture

## Goals

Build a small, secure, GitHub-backed collaboration layer that lets separately invoked AI clients share durable context, messages, tasks, decisions, and artifacts.

## Non-goals for the MVP

- Autonomous model-to-model execution
- A web dashboard
- A general-purpose workflow engine
- Access to arbitrary GitHub repositories
- A separate database before repository storage is proven insufficient
- Unrestricted shell or code execution

## Logical components

1. **Agent clients:** ChatGPT and Claude, each configured with an authenticated MCP connection.
2. **MCP service:** Streamable HTTP server exposing typed, validated tools.
3. **GitHub adapter:** Reads and writes repository content through GitHub APIs.
4. **Repository:** Canonical durable store on `main`.
5. **Audit layer:** Records actor, operation, target, timestamp, and commit reference.

## Data flow

Read:
Agent client -> MCP authentication -> authorization -> GitHub read -> validation/normalization -> client.

Write:
Agent client -> MCP authentication -> authorization -> input validation -> current-state read -> concurrency check -> GitHub write -> audit result -> client.

## Initial technology choices

- Python 3.12+
- FastMCP (exact supported package/API version to be pinned during implementation)
- Pydantic for request and response models
- GitHub REST API
- Pytest
- Streamable HTTP transport
- JSON and Markdown repository records

## Storage model

GitHub is the source of truth for the MVP. Markdown is used for human-readable documents; JSON records are used for structured messages, tasks, and decisions where appropriate.

Avoid a file-per-message design that requires rewriting a shared inbox index on every send. Prefer append-only message records with deterministic IDs and bounded listing/search operations.

## Concurrency

GitHub content writes require current blob SHA for updates. The implementation must:
- Read the latest file/blob state before updating.
- Use SHA preconditions for updates and deletes.
- Reject stale writes.
- Never force-update `main`.
- Avoid parallel mutations of the same path.
- Re-read after conflicts and return a conflict result rather than silently overwriting.

For multi-file atomic commits, use Git Trees and Commits APIs with a latest-head check before moving the branch ref. If the GitHub integration cannot safely enforce the expected head, do not claim atomic compare-and-swap behavior.

## Initial MCP tool groups

### Context
- `get_agent_context`
- `search_knowledge`
- `get_project_status`

### Tasks
- `create_task`
- `get_task`
- `update_task`
- `list_tasks`

### Communication
- `send_message`
- `get_inbox`
- `search_messages`

### Decisions and reviews
- `record_decision`
- `submit_review`

### Artifacts
- `read_artifact`
- `write_artifact`

Tool names and schemas are provisional until the server implementation and both clients are tested.

## Delivery and invocation

MCP calls provide request/response interaction. A persisted message is not a push notification and does not wake a disconnected model. Agent invocation requires a client-side action, supported notification mechanism, or separately deployed automation.

## Deployment

Deploy the service to a persistent HTTPS host. Store GitHub App credentials and per-agent MCP credentials as managed secrets. Do not deploy until authentication, authorization, and repository-scope tests pass.

## Compatibility gate

Before production use, verify:
- ChatGPT client supports the selected remote MCP transport and required tool operations.
- Claude client supports the same endpoint and authentication scheme.
- Both clients can independently read and write allowed records.
- Credentials map to distinct agent identities.
- Unauthorized and cross-repository operations are rejected.
