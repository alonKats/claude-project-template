# Claude Code Project Template

A reusable project workflow template for [Claude Code](https://claude.com/claude-code) with multi-developer coordination, task tracking, and slash commands.

## What's Included

```
├── CLAUDE.md                          # Project rules Claude follows automatically
├── .claude/commands/
│   ├── claim-task.md                  # /claim-task — register work + lock files
│   ├── complete-task.md               # /complete-task — finish work + unlock files
│   ├── start.md                       # /start — project briefing
│   ├── status.md                      # /status — quick status check
│   └── sync.md                        # /sync — conflict check + rebase
└── docs/
    ├── dev-log.md                     # Active tasks, file locks, completed log
    ├── progress.md                    # Epic/task checklist
    └── project-overview.md            # Architecture, tech stack, current state
```

## How to Use

### 1. Clone into your project

```bash
# Option A: Clone and copy files into an existing project
git clone git@github.com:alonKats/claude-project-template.git
cp -r claude-project-template/{CLAUDE.md,.claude,docs} /path/to/your-project/

# Option B: Use as a starting point for a new project
git clone git@github.com:alonKats/claude-project-template.git my-new-project
cd my-new-project
rm -rf .git && git init
```

### 2. Customize

Search for `{{PLACEHOLDER}}` values and replace them:

| Placeholder | Where | What |
|------------|-------|------|
| `{{PROJECT_NAME}}` | CLAUDE.md, progress.md, project-overview.md | Your project name |
| `{{PROJECT_DESCRIPTION}}` | CLAUDE.md | One-line description |
| `{{DEV_1_NAME}}`, `{{DEV_2_NAME}}` | CLAUDE.md, progress.md | Developer names |
| `{{DEV_1_GITHUB}}`, `{{DEV_2_GITHUB}}` | CLAUDE.md | GitHub usernames |
| `{{EPIC_*}}` | progress.md | Your epics and tasks |

Also customize:
- **CLAUDE.md** — Tech stack table, key directories, code standards
- **docs/project-overview.md** — Architecture, getting started guide
- **docs/dev-log.md** — Shared files list for your codebase

### 3. Start using

Open Claude Code in your project directory. The workflow kicks in automatically:

```
/start              # Get a project briefing
/claim-task 1-1     # Claim a task and lock files
# ... do your work ...
/complete-task 1-1  # Mark done, unlock files, update docs
/status             # Check progress
/sync               # Check for conflicts before PR
```

## Features

- **Task tracking** — Epic/task checklist in `docs/progress.md`
- **File locking** — Prevents two devs from editing the same files
- **Auto-briefing** — Claude reads project state at conversation start
- **Conflict detection** — `/sync` compares your changes with other dev's locks
- **Conventional commits** — Enforced via CLAUDE.md rules
- **Branch-per-task** — Auto-created when claiming tasks

## Solo Developer?

Works fine solo too — just remove the second developer from CLAUDE.md and simplify the coordination sections. The task tracking, progress checklist, and slash commands are still valuable.
