# Shared Knowledge Index

This directory contains owner-approved context intended to reduce repeated explanations across agent sessions.

## User and working context

| File | Contents |
|---|---|
| `USER_PROFILE.md` | Education, personal interests, background, academic snapshot, campus activity |
| `TECHNICAL_PROFILE.md` | Languages, skill levels, CS foundations, AI/ML, graphics, CUDA, cybersecurity, hardware, OS |
| `PREFERENCES.md` | Communication, teaching, coding, planning, and collaboration preferences |
| `ACTIVE_PROJECTS.md` | Project and learning-track status index |
| `INTERESTS_AND_GOALS.md` | Technical interests and long-term direction |
| `CAREER_AND_COMMUNITY.md` | Career positioning, portfolio boundaries, and campus activity history |

## Learning library

| File | Contents |
|---|---|
| `../learning/ACADEMIC_STUDY_PROMPTS.md` | Course and study-prompt catalogue |
| `../learning/study-prompts/DAA.md` | Design and Analysis of Algorithms |
| `../learning/study-prompts/DBMS.md` | Database Management Systems |
| `../learning/study-prompts/MIS.md` | Management Information System |
| `../learning/study-prompts/COMPUTATIONAL_TECHNIQUES.md` | Applied mathematics / Computational Techniques |
| `../learning/study-prompts/CYBERSECURITY.md` | Binary exploitation, reverse engineering, pentesting |
| `../learning/study-prompts/GRAPHICS_PROGRAMMING.md` | Graphics pipeline, renderer, ray tracer |
| `../learning/TECHNICAL_LEARNING_ROADMAP.md` | 12-week CUDA, cybersecurity, and AI/ML plan |

The owner stated that the six study prompts supplied in November 2026 were authored by Claude. These repository records are structured summaries, not verbatim originals.

## Project records

| Project | Record |
|---|---|
| GridMind | `../projects/gridmind/OVERVIEW.md` |
| BetterMatrix | `../projects/bettermatrix/OVERVIEW.md` |
| Doom Scroll Kill | `../projects/doom-scroll-kill/OVERVIEW.md` |
| Graphics Programming | `../projects/graphics-programming/OVERVIEW.md` |
| Password Reuse Design | `../projects/password-reuse-design/OVERVIEW.md` |
| Other known repositories | `../projects/other-known-projects.md` |
| Restricted CESA context | `../projects/private/cesa-internal.md` |

## Curation rules

- Keep facts useful to future collaboration; avoid raw conversation dumps.
- Include provenance and last-verified dates where useful.
- Mark uncertain or stale context.
- Do not store passwords, tokens, private keys, recovery codes, health data, or unnecessary sensitive personal information.
- Treat private project records as confidential.
- Do not reuse personal or project context in public material without owner approval.
- If exact original study prompts are later provided, preserve them as originals separately from summaries.

## Retrieval

Agents should load the core profile and preferences at the start of a new session, then retrieve only project- or course-specific context relevant to the current task.