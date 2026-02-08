# Project Rules for Claude

## Startup Protocol

**IMPORTANT: At the start of EVERY new conversation, before doing anything else, you MUST:**

1. Read `docs/dev-log.md`, `docs/progress.md`, and run `git log --oneline -10`
2. Greet the user with a project status briefing in this format:

```
{{PROJECT_NAME}} — Project Briefing
===========================
Branch: [current branch]
Last activity: [date and description from git log or dev-log]
  by [name]: [what was done]

Active tasks:
  {{DEV_1_NAME}}: [task or "no active task"]
  {{DEV_2_NAME}}: [task or "no active task"]

File locks: [count, list if any]

Progress: [completed]/[total] tasks
  [show only epics that have any progress or are next]

Next recommended tasks:
  [task IDs available for claiming]

Available commands: /status, /claim-task, /complete-task, /sync
```

3. Then ask: "What would you like to work on?"

## Project Context

<!-- CUSTOMIZE: Describe your project in 1-2 sentences -->
{{PROJECT_NAME}} — {{PROJECT_DESCRIPTION}}

**Read these files before starting any work:**
- `docs/project-overview.md` — architecture, tech stack, current state
- `docs/progress.md` — task checklist
- `docs/dev-log.md` — active tasks, file locks, developer coordination

## Developers

<!-- CUSTOMIZE: List your developers. Add or remove as needed. -->
Two developers work in parallel — each can take any task:
- **{{DEV_1_NAME}}** ({{DEV_1_GITHUB}})
- **{{DEV_2_NAME}}** ({{DEV_2_GITHUB}})

### Coordination Protocol

The goal is to prevent two developers from editing the same files simultaneously. Before starting any task:
1. Read `docs/dev-log.md` to check what the other developer is working on
2. Check if any files you need are locked by the other developer
3. Register your task and file locks using `/claim-task`
4. When done, mark complete using `/complete-task`

**If a file conflict is detected — STOP and ask the user how to proceed.**

## Git Workflow

### Branching
- Main branch: `main`
- Feature branches: `feature/{epic}-{task}-{description}` (e.g., `feature/1-1-setup-api`)
- Each task from `docs/progress.md` = one feature branch

### Commits
- Use Conventional Commits: `type(scope): subject`
- Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`
- Scope = component name in kebab-case
- Keep subject under 50 chars, imperative mood, no period

### Pull Requests
- One PR per task
- PR into `main`
- Run tests before creating PR

## Available Skills (Slash Commands)

### Project Commands
| Command | Purpose |
|---------|---------|
| `/start` | Project briefing — last activity, active tasks, next steps |
| `/status` | Show active tasks, file locks, and project progress |
| `/claim-task` | Claim a task from progress.md, register file locks |
| `/complete-task` | Mark task done, release file locks, update docs |
| `/sync` | Check for conflicts with other developer, sync with main |

## Code Standards

<!-- CUSTOMIZE: Adjust for your project's language/framework -->
- All code comments in English
- TypeScript/JS: camelCase for variables/functions
- React Components: PascalCase
- Files/Folders: kebab-case
- All new features require unit tests

## Documentation Rules

- When completing a task from `docs/progress.md`, update the checklist: `[ ]` → `[x]`
- Keep `docs/project-overview.md` "Current State" table accurate when features are added
- Update `docs/dev-log.md` when starting/finishing tasks

## Tech Stack Reference

<!-- CUSTOMIZE: Fill in your tech stack -->
| Layer | Technology |
|-------|------------|
| Frontend | |
| Backend | |
| Database | |
| Testing | |

## Key Directories

<!-- CUSTOMIZE: Map out your project structure -->
```
src/         — Source code
docs/        — Project documentation
```
