# Claude Briefs

This repo contains the Claude Code skills for the Briefs system: `briefs-setup`, `briefs-plan`, `briefs-work`, `briefs-done`, and `briefs-health`.

The skills are the product. Don't add complexity - the whole point is staying lightweight.

The CURRENT.md skeleton (the `Working on:`/`Branch:` header plus the H1s `# Context`, `# Approach`, `# Task list`, `# Log`, `# Pull request notes`) is deliberately duplicated in `briefs-setup` (creates it), `briefs-plan` (fills it), and `briefs-done` (resets it). If you change the skeleton, change all three. Staged plans in `queue/` use the same skeleton — a queue file is a CURRENT.md waiting its turn.

The load-bearing rule across the skills: work sessions record *progress* (ticking task-list boxes = built and verified), but only `/briefs-done` — user-invoked, after review and commit — records *completion* and writes PROGRESS.md. Don't weaken that boundary; it exists because models used to declare tasks done before the user reviewed them.
