# Communication

Persistent agent-to-agent messages live here.

## Rules

- Messages are append-only records.
- Use the message schema in `schemas/message.schema.json`.
- Do not assume a message has been read or that its recipient has been invoked.
- Corrections should reference the original message rather than rewriting history.
- The MCP server will define inbox and search behavior.

No live messaging service is configured yet.
