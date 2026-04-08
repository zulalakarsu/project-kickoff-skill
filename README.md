# Project Kickoff Skill

A Claude Code skill that turns "I want to build X" into a complete project plan with architecture, task prompts, and pre-configured permissions — before any code is written.

## What it does

When you start a new project, this skill activates automatically and runs a 4-phase workflow:

1. **Interview** — Asks you questions one at a time until it deeply understands the idea
2. **Research** — Investigates existing solutions, frameworks, and tools, then presents options with tradeoffs
3. **Architecture & Setup** — Creates the project structure, CLAUDE.md, implementation plan, task prompts, and permissions
4. **Handoff** — Hands off to implementation with everything ready to execute

## Why use it

AI agents tend to jump straight into code without understanding the problem. This produces half-finished prototypes with the wrong stack and missing requirements. This skill enforces a planning phase that:

- Catches scope problems before you waste time
- Surfaces existing tools you didn't know about
- Produces self-contained task prompts that fresh agents (or agent teammates) can execute independently
- Sets up safe-by-default permissions so automated work doesn't break things

## Installation

### Option 1: Clone into your skills directory

```bash
git clone https://github.com/akarsulabs/project-kickoff-skill.git
cp -r project-kickoff-skill/skills/project-kickoff ~/.claude/skills/
```

### Option 2: Manual download

Download `skills/project-kickoff/SKILL.md` from this repo and save it to:
- `~/.claude/skills/project-kickoff/SKILL.md` (global, all projects)
- Or `.claude/skills/project-kickoff/SKILL.md` (single project)

## Usage

Start a new Claude Code session in an empty directory and just describe your idea:

```
I want to build a Chrome extension for deepfake detection
```

The skill activates automatically. It interviews you, researches the space, then produces:

```
my-project/
├── CLAUDE.md              # Project context for future sessions
├── .claude/
│   └── settings.json      # Pre-configured safe permissions
└── tasks/                 # Self-contained task prompts
    ├── 01-project-setup.md
    ├── 02-core-module.md
    └── ...
```

## Features

- **One question at a time** — Real conversation, not a survey form
- **Research-driven** — Uses web search and GitHub to find existing solutions before deciding
- **Options not decisions** — Always presents 2-3 paths with tradeoffs and lets you choose
- **Self-contained tasks** — Each task is a complete prompt that any fresh AI session can pick up
- **Safe-by-default permissions** — Auto-approves reads, tests, and lints; always asks before commits, installs, deploys
- **Stack-aware** — Adapts permissions and patterns to your tech stack (Python, TypeScript, Modal, Supabase, etc.)

## Compatibility

Built for [Claude Code](https://claude.com/claude-code). Should work with any AI coding agent that reads from `~/.claude/skills/` or `.claude/skills/`.

## License

MIT — see [LICENSE](LICENSE)

## Contributing

PRs welcome. If you find the workflow could be improved or have ideas for new phases, open an issue first to discuss.
