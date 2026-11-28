# ADR 0001: GitHub as the Source of Truth

- Status: Accepted
- Date: 2026-11-29
- Decision owner: Repository owner

## Context

Two independently invoked AI agents need shared, durable context and communication. The system should avoid a separate database during the initial implementation and retain an inspectable history.

## Decision

Use this private GitHub repository as the canonical persistence layer. Expose controlled reads and writes through a remote MCP server. The server is an interface and authorization boundary, not the primary database.

## Alternatives considered

1. Shared database as primary storage — deferred due additional infrastructure and synchronization complexity.
2. Direct GitHub access from each agent — rejected as the only interface because it does not provide a consistent tool contract or reliable per-agent identity.
3. MCP server with ephemeral in-memory state — rejected because it does not provide durable shared state.

## Consequences

- Git history provides durable change history.
- Markdown and JSON remain inspectable without the MCP service.
- Write concurrency and conflict handling must be implemented carefully.
- The MCP server must enforce repository scope and per-agent authorization.
- A GitHub commit does not itself notify or invoke another agent.
