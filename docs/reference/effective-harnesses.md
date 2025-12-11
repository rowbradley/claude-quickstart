# Effective Harnesses for Long-Running Agents

**Source:** https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
**Published:** November 26, 2025
**Author:** Justin Young (Anthropic)

---

## Overview

Anthropic research on enabling AI agents to make consistent progress across multiple context windows. The core challenge: agents work in discrete sessions with no memory of previous work, requiring solutions to bridge coding sessions effectively.

## Core Problem

Long-running agents face a critical limitation: "they must work in discrete sessions, and each new session begins with no memory of what came before." This forces agents to repeatedly reorient themselves, reducing efficiency and causing implementation errors.

## Solution Architecture

### Two-Part Solution

**Initializer Agent:** The first session uses a specialized prompt to establish the environment with:
- An `init.sh` script for running development servers
- A `claude-progress.txt` file logging agent activities
- An initial git commit showing added files

**Coding Agent:** Subsequent sessions receive instructions to work incrementally and maintain clean code states suitable for merging to a main branch.

## Environment Management Components

### Feature List

The initializer agent creates a comprehensive JSON file with 200+ features from the user's specification. Each feature includes:
- Category designation
- Detailed description
- Step-by-step verification steps
- A `passes` field (initially false)

"It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality," agents are instructed regarding this file.

### Incremental Progress

Coding agents work on one feature at a time, committing progress to git with descriptive messages and updating progress files. This approach eliminates wasted effort recovering from partial implementations.

### Testing Requirements

Agents explicitly use browser automation tools (Puppeteer MCP) to verify features end-to-end as users would, identifying bugs invisible from code inspection alone.

## Session Startup Protocol

Each session begins with:
1. Running `pwd` to confirm working directory
2. Reading git logs and progress files
3. Selecting the highest-priority incomplete feature
4. Implementing incrementally
5. Committing changes with clear documentation

## Documented Failure Modes and Solutions

The research identifies four common problems:

| Problem | Solution |
|---------|----------|
| Premature project completion | Set up feature lists; read them at session start |
| Buggy/undocumented code | Initialize git repos; run basic tests before new features |
| Incomplete feature marking | Use testing tools; only mark features passing after verification |
| Environment setup confusion | Write `init.sh` scripts; read them at session start |

## Results

This framework successfully guided Claude Opus 4.5 through building a claude.ai clone, maintaining progress across many context windows while preserving code quality and documentation.

## Future Directions

The authors note uncertainty about whether single general-purpose agents outperform multi-agent architectures with specialized testing, QA, and code cleanup agents. They also acknowledge the approach is currently optimized for full-stack web development and could potentially generalize to scientific research or financial modeling.

---

## Key Takeaways for Your Projects

1. **Feature lists with pass/fail are the source of truth** - not your memory, not the code
2. **One feature at a time** - complete it, verify it, commit it
3. **Session startup is sacred** - always orient before coding
4. **Git is your safety net** - commit after every working increment
5. **Verification must be explicit** - "it looks done" isn't done
