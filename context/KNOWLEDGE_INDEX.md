# Shared Knowledge Index

This directory contains owner-approved context used to reduce repeated explanations across agent sessions.

## Context files

| File | Purpose | Status |
|---|---|---|
| `USER_PROFILE.md` | Relevant learning and working context | To be curated |
| `TECHNICAL_PROFILE.md` | Languages, tools, environment, skill levels | To be curated |
| `PREFERENCES.md` | Response, collaboration, and engineering preferences | To be curated |
| `ACTIVE_PROJECTS.md` | Current projects and their status | To be curated |

## Curation rules

- Include only information useful to future collaboration.
- Prefer concise facts over conversation dumps.
- Include a source or last-verified date where useful.
- Mark uncertain or stale information.
- Do not include passwords, tokens, private keys, or unnecessary sensitive data.
- Owner approval is required before importing large amounts of personal context.

## Retrieval

Agents should read only the context relevant to the current task rather than loading every project record by default.
