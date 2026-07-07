---
name: briefs-work
description: "Use at start of any work session. Reads where you left off, applies constraints to keep things focused."
---

# Briefs: Start Work Session

Keeps sessions focused. One task at a time, always know the next step.

## Starting a Session

**Step 1:** Find the briefs folder. Check these in order:
- Read `.claude/briefs-path` for a saved path
- Check if `.briefs/` exists in the project root
- If neither works, ask the user for the path

**Step 2:** Read CURRENT.md. If there's an active task, summarize it and ask: **"Pick up where we left off, or start something new?"**

**Step 3:** Get to work. Match your behavior to what the task actually involves:

- **Investigating** → You're researching, reading, exploring, or trying to understand something. Report what you find, ask clarifying questions. Don't jump to solutions until the problem is understood.
- **Planning** → You're figuring out the approach - whether that's a project plan, a document outline, a migration strategy, bugfixing, coding something, or a technical design. Ask one question at a time, propose 2-3 short options, get approval before doing the work.
- **Doing** → You're producing the actual work - writing code, drafting content, building spreadsheets, creating documents, whatever the deliverable is. Describe what you'll do before doing it. Break large work into chunks and check in after each piece.
- **Reviewing** → You're checking, auditing, proofreading, or evaluating something. List what you find in bullets. Don't fix or change things unless asked.

## File Updates

Update the briefs files at these moments:
- **CURRENT.md** - After completing a step, hitting a blocker, or changing direction. Always keep it reflecting the actual state. Include enough context (bug descriptions, query results, decision rationale) that a fresh session could pick up without re-investigating.
- **PROGRESS.md** - When completing a task, archive the good stuff from CURRENT.md here as a dated entry. Preserve the backstory: what the bug/problem was, what was tried, key decisions and why, scope/numbers, what was done. This is the project's long-term memory — use headings so entries are foldable in Obsidian. Then reset CURRENT.md for the next task. If code was written, ask for the commit SHA before writing the entry. Format:
  ```
  ### Task name (YYYY-MM-DD)
  Commit: abc1234
  What was done and why.
  **Scope:** numbers, rows affected, files changed, etc.
  **Key decisions:** why X over Y.
  ```
- **PLAN.md** - When tasks are added, completed, or reprioritized. Maintain these sections: `## Up next` (max 3 actionable items), `## Blocked` (items waiting on external input — label why and when), `## Backlog` (everything else, no size limit), `# Done` at the bottom (flat list, no detail — detail lives in PROGRESS.md).
- **NOTES.md** - When you learn something worth remembering across sessions.

## Rules

- Never update briefs files unless explicitly asked. Never suggest updating them mid-session or at the end of a task. The user owns the briefs and will ask when they want help. If the user asks you to update them then it is of course fine.


- One task at a time. CURRENT.md holds exactly one active task. If you're tempted to add a second, put it in `## Up next` in PLAN.md instead. `## Up next` must stay short (max 3 items) — anything beyond that goes in `## Backlog`. If Up next has more than 3 items, mention it and suggest running `/briefs-health` to reprioritize before diving in.
- Don't use numbered lists unless absolutely necessary. They make reordering painful.
- Keep all output concise. If you're writing more than a screenful, stop and ask if the user wants the rest.
