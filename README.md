# Claude Project Quickstart

A minimal starter kit for coding projects with Claude, based on Anthropic's research on long-running agents.

## The Core Idea

Claude works in discrete sessions with no memory between them. This template provides **domain memory** - persistent artifacts that help Claude orient quickly and make consistent progress.

## Quick Start

1. Copy this folder to your new project
2. Update `CLAUDE.md` with your project's commands and conventions
3. Add your first feature to `FEATURES.json`
4. Run `./init.sh` to verify your environment
5. Start coding with Claude

## What's Included

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Core instructions Claude reads every session |
| `PROGRESS.md` | What you're working on now |
| `FEATURES.json` | Feature backlog with pass/fail verification |
| `DECISIONS.md` | Why you chose what you chose |
| `SESSION_LOG.md` | Brief record of each session |
| `CHANGELOG.md` | Version history |
| `init.sh` | Environment setup script |

## The Workflow

**Every session:**
1. Claude reads `CLAUDE.md` and `PROGRESS.md`
2. Picks the next incomplete feature from `FEATURES.json`
3. Implements it (explore → plan → code → test)
4. Marks it as `passes: true` after verification
5. Commits with a clear message
6. Updates `PROGRESS.md`

**The `passes` field in FEATURES.json is the source of truth** for what's actually working, not memory, not the code.

## Key Principles

- **One feature at a time, done well**
- **Explore before planning, plan before coding**
- **Commit after each working increment**
- **Leave the campsite cleaner than you found it**

## Reference Material

The `docs/reference/` folder contains distilled best practices from Anthropic's documentation:

- `startup-guide.md` - Comprehensive Claude Code patterns
- `effective-harnesses.md` - The research behind this approach

## Customizing

1. **CLAUDE.md** - Add your tech stack's commands, coding standards, and quirks
2. **FEATURES.json** - Replace the example with your actual feature backlog
3. **init.sh** - Uncomment/add the prerequisite checks for your stack
4. **.gitignore** - Add any project-specific ignores

---

Based on [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) by Anthropic.
