# Project Name

[One-line description of what this is]

## Session Startup

1. Read this file and `PROGRESS.md`
2. Run `git status` and `git log --oneline -5`
3. State your plan before coding

## Workflow Rules

### 1. Explore Before Planning
Before proposing any implementation:
- Read relevant existing code
- Understand current patterns
- Identify files that will be touched

### 2. Plan Before Coding
Before writing any code:
- State what you're going to do
- List files to create/modify
- Get explicit approval for non-trivial changes

Use "think hard" for complex decisions. Use "ultrathink" for architectural choices.

### 3. Test Before Marking Complete
A feature is NOT done until:
- Tests exist and pass
- Manual verification confirms behavior
- Code is committed with clear message

### 4. Atomic Progress
- One feature at a time, done well
- Commit after each working increment
- Update PROGRESS.md after commits

## Commands

```bash
# Development
# [Your dev commands here]

# Testing
# [Your test commands here]

# Build
# [Your build commands here]
```

## Code Standards

- Simple > clever
- Explicit > implicit
- Clear naming over clever naming
- No `unwrap()` or equivalent in production code
- Doc comments on public functions

## Versioning

**Commit after:**
- Each working increment (tests pass, feature works)
- Before switching tasks or ending session

**Push after:**
- Feature completion with passing tests
- Any substantive progress you'd hate to lose

## Anti-Patterns (AVOID)

- Implementing before planning
- Large changes touching many files at once
- Skipping tests to move faster
- Guessing at requirements instead of asking
- Bandaid fixes instead of proper solutions
- Leaving dead code "just in case"
- Claiming a feature is done without verification

## Campsite Rule

Leave every file cleaner than you found it.

When changing direction: remove dead code, delete unused files, update stale tests. No commented-out code in commits. No orphaned files.

## Decision Log

Track significant decisions in `DECISIONS.md`:
```markdown
## YYYY-MM-DD: Decision Title
**Context:** Why this came up
**Decision:** What we chose
**Rationale:** Why
```

## Progress Tracking

Maintain `PROGRESS.md` - read it at session start, update it after commits.

Feature status lives in `FEATURES.json` - the `passes` field is the source of truth for what's actually working.
