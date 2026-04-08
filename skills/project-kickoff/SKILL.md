---
name: project-kickoff
description: Use when starting a new project, exploring a new idea, or when the user says they want to build something new. Activates before any code is written. Interviews the user, researches the landscape, and produces a complete architecture plan with task prompts and project permissions.
version: 1.0.0
license: MIT
---

# Project Kickoff

## Overview

Interview the user to deeply understand their idea, research the landscape, then produce an architecture plan with self-contained task prompts and pre-configured permissions before any code is written.

This skill solves a common problem: AI agents jumping straight into code without understanding what's actually being built. The result is usually a half-finished prototype that doesn't match the user's vision and uses the wrong stack.

## When to Use

- User says "I want to build..." or "new project" or "let's start something"
- User describes an idea without an existing codebase
- User asks to plan a new feature large enough to be its own project

## Phase 1: Interview

Ask questions ONE AT A TIME. Do not batch questions. Wait for each answer before asking the next.

**Questions to cover (adapt to the project):**

1. What exactly are we building? What does it do?
2. Who is the target user? Who cares about this?
3. What platforms? (web, mobile, extension, CLI, API, etc.)
4. What should the core user experience look like?
5. What happens in the happy path? Walk me through it.
6. Offline or online? Local or cloud?
7. Free, paid, or freemium? Any monetization plan?
8. What's the timeline? MVP scope vs full vision?
9. What do you already have? (existing code, models, research, designs)
10. Any specific technologies you want or need to use?
11. Any integrations? (third-party APIs, databases, auth providers)
12. Who else is involved? Solo or team?

**Rules:**
- Ask follow-up questions when answers are vague
- Push back if scope is too large — help narrow to MVP
- Keep going until you can explain the project back to the user clearly
- Summarize your understanding and ask "Did I get this right?" before moving on
- Do NOT move to Phase 2 until the user confirms

## Phase 2: Research

Use available tools (web search, documentation lookups, GitHub search) to investigate the landscape:

1. **Existing solutions** — Search for similar products, extensions, apps. What exists? What's missing?
2. **Open source** — Find repos to build on or learn from. Check GitHub stars, recent activity, license.
3. **Frameworks & tools** — Best tech stack options for this specific project. Compare 2-3 approaches.
4. **Models & APIs** (if AI/ML involved) — Latest models, benchmarks, inference options (local vs cloud vs edge)
5. **Recent research** (if relevant) — Papers, blog posts, benchmarks from the last 6 months

**Present findings as OPTIONS with tradeoffs:**

For each major decision, present 2-3 paths:
- Path A: [approach] — Pros: ... / Cons: ... / Best if: ...
- Path B: [approach] — Pros: ... / Cons: ... / Best if: ...
- Recommended: [which and why]

Let the user choose. Do not decide for them.

## Phase 3: Architecture & Project Setup

After the user approves the direction:

### 3a: Create Project Structure
- Initialize the repo (or confirm existing structure)
- Set up the project directory
- Create `.gitignore`, `package.json` / `requirements.txt` / etc.

### 3b: Write CLAUDE.md
Create a comprehensive CLAUDE.md at the project root containing:
- Project description and goals
- Tech stack and architecture overview
- Key directories and what lives where
- Setup commands (install, dev, test, build, deploy)
- Important conventions and patterns
- Known gotchas

### 3c: Write Implementation Plan
Break the project into tasks. Each task should be:
- **Small** — 5-15 minutes of work for an agent
- **Self-contained** — Can be done independently with minimal context
- **Ordered** — Dependencies are clear
- **Verifiable** — Has a concrete "done" condition

### 3d: Generate Task Prompts
Save each task as a separate file in `/tasks/` directory:

```
tasks/
  01-project-setup.md
  02-core-module.md
  03-api-layer.md
  ...
```

Each task file should be a complete prompt that a fresh AI session or agent teammate can execute:

```markdown
# Task: [Name]
## Depends on: [task numbers]
## Context
[What this task is about, why it matters]
## Requirements
[Exact specifications — file paths, functions, behaviors]
## Steps
[Ordered steps to complete]
## Verification
[How to confirm this task is done — tests to run, behavior to check]
## Files to create/modify
[Explicit list]
```

### 3e: Set Up Project Permissions
Create `.claude/settings.json` with **moderately conservative** pre-approved permissions. The goal: skip approval prompts for safe routine read/test/lint operations, but ALWAYS ask before installs, deploys, commits, pushes, or anything that touches external services or production.

**Default safe template (start here):**

```json
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git diff:*)",
      "Bash(git log:*)",
      "Bash(git branch)",
      "Bash(git show:*)",
      "Bash(npm test:*)",
      "Bash(npm run lint:*)",
      "Bash(npm run typecheck:*)",
      "Bash(npm run build:*)",
      "Bash(pytest:*)",
      "Bash(ruff:*)",
      "Bash(mypy:*)",
      "Bash(ls:*)",
      "Bash(cat:*)",
      "Bash(pwd)",
      "Bash(which:*)",
      "Read(**)",
      "Edit(src/**)",
      "Edit(tests/**)",
      "Write(src/**)",
      "Write(tests/**)",
      "Write(docs/**)"
    ],
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(rm -r:*)",
      "Bash(sudo:*)",
      "Bash(git push --force:*)",
      "Bash(git push -f:*)",
      "Bash(git reset --hard:*)",
      "Bash(git clean -fd:*)",
      "Bash(npm publish:*)",
      "Bash(yarn publish:*)",
      "Write(.env)",
      "Write(.env.*)",
      "Write(**/secrets/**)",
      "Write(**/.git/**)",
      "Edit(.env)",
      "Edit(.env.*)"
    ]
  }
}
```

**What stays in the "ask first" zone (do NOT add these to allow):**
- `git add`, `git commit`, `git push` — every commit/push gets confirmed
- `npm install`, `pip install` — package installs need approval
- `git checkout`, `git branch -d` — branch changes need approval
- Deploy commands — production deploys to any platform
- Anything that writes outside `src/`, `tests/`, `docs/`

**Adapt for the project's stack** by adding READ/TEST commands only, not deploys:
- **Python**: add `Bash(uv run:*)`, `Bash(python -m pytest:*)`
- **Cloud GPU (Modal/RunPod)**: add run/log commands but NOT deploy
- **Database (Supabase/Postgres)**: add status/diff commands but NOT db reset/push
- **Hosting (Vercel/Netlify)**: add list/log commands but NOT prod deploy
- **GitHub**: add view/list commands but NOT merge/close
- **Docker**: add ps/logs but NOT run/rm

**Principles:**
- Read-only is always safe to allow
- Tests and linting are always safe to allow
- Local builds are safe (they don't touch external systems)
- Anything that modifies remote state, deploys, publishes, or commits stays manual
- Anything destructive (`rm -rf`, force push, hard reset) goes in **deny**, not just unlisted

Show the user the generated settings and ask: "I've set up moderate permissions — automated tests, linting, and reads but you'll still confirm commits, installs, and deploys. Want to add or remove anything?"

### 3f: Present the Plan
Show the user:
- Architecture overview
- Full task list with dependencies
- Estimated complexity per task
- Suggested team structure (if using parallel agents)
- Generated `.claude/settings.json` permissions

Ask: "Should I proceed with implementation, or do you want to adjust anything?"

## Phase 4: Handoff to Implementation

Once approved:
- If using parallel agents: suggest team structure and spawn workers
- If solo: start executing tasks in order
- Each task follows TDD where applicable
- After each task, run verification before moving to next

## Common Mistakes

- Jumping to code before understanding the idea — ALWAYS interview first
- Asking all questions at once instead of one at a time — conversation, not survey
- Choosing technologies without researching alternatives — always present options
- Writing vague task descriptions — task prompts must be executable by a fresh agent
- Skipping verification steps — every task needs a "done" condition
- Over-scoping the MVP — help the user cut ruthlessly
- Setting permissions too liberal — when in doubt, leave it in "ask" zone
