<p align="center">
  <img src="logo.svg" width="80" alt="Claude Briefs logo">
</p>

<h1 align="center">Claude Briefs</h1>

<p align="center">Keep it brief. A lightweight focus system for working with Claude Code.</p>

---

Briefs is a set of [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code) that help you and Claude stay focused across sessions. One task at a time, always know the next step.

It works by maintaining a small set of markdown files that act as shared working memory between you and Claude. No database, no app - just files you can keep anywhere (in your repo, in Obsidian, wherever).

## What you get

Four markdown files:

- **CURRENT.md** - The heart of it. What you're working on right now, next step, blockers. Claude reads this at the start of every session.
- **PLAN.md** - The bigger picture. Phases, tasks, the full scope.
- **PROGRESS.md** - What's done. Completed tasks, key decisions.
- **NOTES.md** - Things worth remembering across sessions.

Three skills:

- `/briefs-setup` - Creates the files. Asks where you want them.
- `/briefs-work` - Starts a session. Reads where you left off, keeps Claude focused.
- `/briefs-health` - Audits the briefs when a project feels muddled or stalled, and drives a reprioritization.

## Install

Copy the skill folders into your Claude Code skills directory:

```bash
cp -r briefs-setup briefs-work briefs-health ~/.claude/skills/
```

## Usage

In any project, run:

```
/briefs-setup
```

It'll ask where to put the briefs folder - in the project (`.briefs/`) or somewhere else (Obsidian vault, shared docs, wherever). Then it creates the files and saves the path so Claude remembers it.

At the start of each work session:

```
/briefs-work
```

Claude reads CURRENT.md, tells you where you left off, and asks if you want to pick up or start something new. From there it matches its behavior to the task - investigating, planning, doing, or reviewing - and checks in regularly instead of dumping walls of text.

## Why

LLMs are eager. They'll generate 200 lines of code when you asked a question. They'll refactor things you didn't ask about. They'll propose solutions before understanding the problem.

Briefs fixes this by giving Claude (and you) a shared sense of "where are we" and "what's next". It's a focusing tool for both sides of the conversation.

## License

MIT
