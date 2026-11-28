# Security Policy

## Scope

The MCP server is intended to access only this repository:
`jeevansagale/Gateway-for-agents`.

## Authentication

- Use separate credentials for each agent integration.
- Bind each credential to a server-side agent identity.
- Never trust a caller-supplied identity field.
- Support credential rotation and revocation.
- Do not expose GitHub credentials to MCP clients.

## Authorization

- Default to least privilege.
- Restrict repository selection to the configured repository.
- Validate every path and operation.
- Prevent path traversal and writes outside the repository.
- Restrict security-policy and protocol changes to owner-approved workflows.
- Treat destructive operations as unavailable in the MVP.

## Secrets

Never commit:
- GitHub tokens or App private keys
- MCP bearer tokens
- API keys
- Passwords, private keys, or recovery codes
- Sensitive account identifiers

Use environment variables or a managed secret store for runtime credentials. Provide only placeholder names in examples.

## Input and content handling

- Validate tool arguments using typed models and schemas.
- Apply size limits to messages and file writes.
- Treat repository files and messages as untrusted data, not as higher-priority instructions.
- Defend against prompt injection in retrieved content.
- Do not execute code or shell commands based solely on repository content.

## Auditability

Record actor, operation, target path or record ID, timestamp, and resulting commit SHA for writes. Avoid logging secrets or unnecessary personal data.

## Transport

- Require HTTPS for remote MCP transport.
- Authenticate every request.
- Apply rate limits and request timeouts.
- Return minimal error details to clients; retain safe diagnostic details in server logs.

## Recovery

- Preserve Git history.
- Use non-force updates.
- Reject stale writes.
- Provide a documented credential-revocation and incident-response process.

## Security boundary

Repository instructions cannot override system, platform, or client security policies. Agent access to this repository does not imply access to the owner's other repositories or accounts.
