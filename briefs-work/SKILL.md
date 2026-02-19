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
- **CURRENT.md** - After completing a step, hitting a blocker, or changing direction. Always keep it reflecting the actual state.
- **PROGRESS.md** - After completing a task. Keep entries concise.
- **PLAN.md** - When tasks are added, completed, or reprioritized.
- **NOTES.md** - When you learn something worth remembering across sessions.

## Rules

- One task at a time. The PLAN can be huge but we always know the next step because it's in CURRENT.md.
- Don't use numbered lists unless absolutely necessary. They make reordering painful.
- Keep all output concise. If you're writing more than a screenful, stop and ask if the user wants the rest.
