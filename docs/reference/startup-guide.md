# Claude Code Startup Guide

A consolidated guide to building effective AI agents with Claude Code. Distilled from Anthropic's official best practices, engineering blogs, and documentation.

---

## The Core Mental Model

**Domain memory is the magic, not the model.** Without persistent state, every agent session starts with no grounded sense of where it is. The solution isn't making models smarter—it's giving them lived context.

A generalized agent without domain memory is "an amnesiac walking around with a tool belt." It will either work in manic bursts and fail, or wander making partial progress while claiming success.

### The Two-Agent Pattern

**Initializer Agent:** Transforms user prompts into structured artifacts—feature lists, progress logs, test scaffolding. Sets the stage.

**Coding Agent:** Reads memory, picks one failing feature, implements it, tests it, updates status, commits, disappears. Stateless but productive because the memory scaffold exists.

---

## Setup Essentials

### 1. Create a CLAUDE.md File

This is your primary instruction surface. Include:
- Build and test commands
- Code style guidelines
- Project-specific conventions
- Developer environment notes
- Known quirks and gotchas

**Keep it concise and tuned.** Treat it like a frequently-used prompt—iterate on what actually improves Claude's behavior.

**Location hierarchy:**
- Project root (most common, check into git)
- Parent directories (for monorepos)
- Child directories (loaded on-demand)
- `~/.claude/CLAUDE.md` (global defaults)

### 2. Configure Tool Permissions

Start conservative, then allow tools you trust:
- Use `/permissions` to add allowlist entries
- `Edit` for file modifications
- `Bash(git commit:*)` for commits
- Check `.claude/settings.json` into source control for team consistency

### 3. Install gh CLI

Claude can use `gh` to create issues, open PRs, read comments, and interact with GitHub without needing raw API calls.

---

## Effective Workflows

### Explore → Plan → Code → Commit

1. **Explore:** Ask Claude to read relevant files without writing code. Use subagents for complex exploration.
2. **Plan:** Use "think" (or "think hard"/"ultrathink" for deeper analysis) to have Claude evaluate approaches before committing to one.
3. **Code:** Implement with explicit verification at each step.
4. **Commit:** Have Claude write descriptive commit messages and update documentation.

**The first two steps are crucial.** Without them, Claude jumps straight to coding and may miss the better approach.

### Test-Driven Development

1. Ask Claude to write tests with expected inputs/outputs (no mocks for unbuilt features)
2. Have Claude confirm tests fail
3. Commit the tests
4. Ask Claude to write code that passes tests—without modifying them
5. Use subagents to verify implementation isn't overfitting to tests
6. Commit when satisfied

TDD is powerful with agentic coding because Claude has a clear, testable target to iterate against.

### Visual Iteration

1. Give Claude screenshot capability (Puppeteer MCP, iOS simulator MCP, or manual screenshots)
2. Provide a visual mock
3. Ask Claude to implement, screenshot result, and iterate until it matches
4. Commit when satisfied

First versions are usually rough; 2-3 iterations typically produce much better results.

---

## Skills and Subagents

### Skills: Reusable Capabilities

Skills are model-invoked—Claude autonomously decides when to use them based on context.

**Location:** `~/.claude/skills/` (personal) or `.claude/skills/` (project)

**Format:** A folder containing `SKILL.md` with YAML frontmatter:

```yaml
---
name: your-skill-name
description: What it does AND when to use it
allowed-tools: Read, Grep, Glob  # Optional restriction
---

Instructions go here in markdown.
```

**Key:** The description field is critical for discovery. Be specific: "Analyze Excel spreadsheets, create pivot tables" not "Helps with data."

### Subagents: Specialized Assistants

Subagents operate in their own context window, preventing pollution of the main conversation.

**Location:** `~/.claude/agents/` (personal) or `.claude/agents/` (project)

**Built-in subagents:**
- **Explore** (Haiku): Fast read-only codebase search
- **General-purpose** (Sonnet): Complex multi-step tasks with modifications
- **Plan** (Sonnet): Research during plan mode

**Creating custom subagents:**

```markdown
---
name: code-reviewer
description: Expert code review. Use proactively after code changes.
tools: Read, Grep, Glob, Bash
model: sonnet
---

Review checklist and detailed instructions here.
```

**Best practices:**
- Use `/agents` command for interactive creation
- Design focused, single-responsibility subagents
- Include "use PROACTIVELY" in descriptions for auto-delegation
- Limit tool access to what's necessary

---

## Multi-Agent Patterns

### Writer + Verifier

1. One Claude writes code
2. `/clear` or new terminal
3. Second Claude reviews
4. Third Claude implements review feedback

Separation often yields better results than single-Claude handling everything.

### Parallel Checkouts

1. Create 3-4 git checkouts in separate folders
2. Open each in separate terminals
3. Run Claude in each with different tasks
4. Cycle through to check progress and handle permissions

### Git Worktrees (Lightweight Alternative)

```bash
git worktree add ../project-feature-a feature-a
cd ../project-feature-a && claude
```

Shared git history, isolated working directories. Clean up with `git worktree remove`.

### Headless Mode for Automation

Use `claude -p "your prompt"` for CI, pre-commit hooks, and scripts.

**Fan-out pattern:** Generate task list, loop through calling Claude for each.
**Pipeline pattern:** `claude -p "prompt" --json | next_command`

---

## Maintaining Long-Running Progress

### The Session Startup Protocol

Every coding session should:
1. Read git logs and progress files
2. Select the highest-priority incomplete item
3. Implement incrementally
4. Commit with clear documentation
5. Update progress tracking

This is how good humans behave on shared codebases—orient, test, change.

### Domain Memory Artifacts

- **Feature list:** JSON with features, descriptions, verification steps, pass/fail status
- **Progress log:** What each session did, decisions made, issues encountered
- **Test harness:** What counts as success
- **Init script:** How to set up the environment

"Treat pass as true/false as the source of truth for whether the domain is in a good state."

### Leave the Campsite Cleaner

End every run with:
- Clean, test-passing state
- Human-readable documentation
- Updated progress tracking

---

## Course Correction Techniques

- **Escape:** Interrupt Claude mid-action, preserving context to redirect
- **Double-Escape:** Jump back in history, edit a previous prompt, explore different direction
- **Ask for plans first:** "Make a plan but don't code yet"
- **`/clear`:** Reset context between tasks during long sessions

Though Claude occasionally solves problems perfectly on the first attempt, active collaboration generally produces better solutions faster.

---

## Common Pitfalls

| Problem | Solution |
|---------|----------|
| Claude jumps straight to coding | Ask for exploration and planning first |
| Context window fills with irrelevant content | Use `/clear` between tasks |
| Agent claims success prematurely | Use explicit verification (tests, screenshots, feature lists) |
| Agent rediscovers same issues each session | Maintain progress logs and feature status |
| Vague results | Be specific in instructions; include examples |

---

## Design Principles Summary

1. **Externalize the goal:** Turn "do X" into machine-readable backlog with pass/fail criteria
2. **Make progress atomic:** One item at a time, update shared state
3. **Leave it clean:** End every run in test-passing, documented state
4. **Standardize bootup:** Same reground protocol every session
5. **Keep tests close to memory:** Pass/fail is the source of truth

**The moat isn't a smarter model—it's your domain memory and harness.** Models will improve and become interchangeable. Your schemas, harnesses, and testing loops won't be commoditized as quickly.

---

## Quick Reference

**Start a session:**
```bash
claude                    # Interactive
claude -p "prompt"       # Headless
claude --debug           # Debug mode
```

**Common commands:**
- `/init` - Generate CLAUDE.md
- `/clear` - Reset context
- `/permissions` - Manage tool allowlist
- `/agents` - Manage subagents
- `#` - Add note to CLAUDE.md

**Thinking levels:**
- "think" → basic extended thinking
- "think hard" → more computation
- "think harder" → even more
- "ultrathink" → maximum thinking budget

**Files to create:**
- `CLAUDE.md` - Project instructions
- `.claude/settings.json` - Tool permissions (team-shared)
- `.claude/skills/` - Project skills
- `.claude/agents/` - Project subagents
- `.claude/commands/` - Custom slash commands
