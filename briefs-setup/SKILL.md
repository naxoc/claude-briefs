---
name: briefs-setup
description: "Sets up Claude Briefs structure in any project - creates a briefs directory with CURRENT.md, PLAN.md, PROGRESS.md, NOTES.md"
---

# Setup Claude Briefs

Creates the Briefs project management structure in the current project. Briefs is a lightweight system for managing focus across sessions - for both humans and LLMs.

## What This Creates

A briefs directory with four files:
- **CURRENT.md** - The heart of the system. Current phase, tasks, context.
- **PLAN.md** - The larger project plan, broken into phases with tasks.
- **PROGRESS.md** - Completed tasks and decision log. Updated after each task.
- **NOTES.md** - Technical notes and references.

## Steps

**1. Ask where to put the briefs folder**

Ask: "Where should I create the briefs folder?"

Present two options:
- **With this project** - creates `.briefs/` in the project root. Suggest adding `.briefs/` to `.gitignore` (these are working notes, not source code).
- **Somewhere else** - user provides an absolute path. Good for people who keep notes in Obsidian, a shared docs folder, or anywhere outside the repo.

**2. Create the directory**
```bash
mkdir -p <chosen-path>
```

**3. Save the path**

Create `.claude/briefs-path` containing the absolute path to the briefs folder. This lets `briefs-work` find it automatically in future sessions.

```bash
mkdir -p .claude
echo "<absolute-path-to-briefs-folder>" > .claude/briefs-path
```

If `.briefs/` was chosen inside the project, store the absolute path anyway for consistency.

**4. Create CURRENT.md**
```markdown
# Current Task

## Context
[Anything needed to pick this back up cold. Ask the user for context about the current task, and save it here.]

## Next move
[One concrete next step]
- [ ] Task
```

**5. Create PLAN.md**
```markdown
# Project Plan

## Goal
[One sentence: what is this project building/solving?]

---

## Up next
[Max 3 items — what's actually happening now]
- [ ] Task

## Blocked
[Items waiting on external input — include reason and date blocked]

## Backlog
[Everything else that needs doing, in rough priority order]
- [ ] Task

# Done
[Flat list of completed items — no detail, that lives in PROGRESS.md]
```

**6. Create PROGRESS.md**
```markdown
# Progress

## Completed
[Log completed tasks here with date and time]

## Decisions
[Key decisions and why they were made]
```

**7. Create NOTES.md**
```markdown
# Notes

[Key learnings, gotchas, and reference material]
```

**8. If project-local, offer to gitignore**

If the briefs folder is inside the project, check if `.gitignore` exists and offer to add the folder to it.

**9. Confirm completion**
Show what was created, where it lives, and suggest running `/briefs-work` to start a session.
