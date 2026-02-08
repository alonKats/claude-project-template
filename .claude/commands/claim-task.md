---
description: "Claim a task from progress.md — register active work and file locks"
argument-hint: "Task ID (e.g., 1-1)"
---

# Claim Task

Register a task as actively being worked on. This prevents the other developer from editing the same files.

**Usage**: `/claim-task 1-1`

**Arguments**: $ARGUMENTS

## Steps

1. **Parse arguments** — extract task ID
   - If missing, read `docs/progress.md` and show available tasks, ask which one to claim
   - Ask the user which developer they are if not obvious from context

2. **Read `docs/progress.md`** — find the task, confirm it exists and is unclaimed (`[ ]`)

3. **Read `docs/dev-log.md`** — check Active Tasks table:
   - If this developer already has an active task, warn the user
   - If the task is already claimed by the other dev, STOP and inform

4. **Determine files to lock** based on the task:
   - Analyze the task description to identify which files/directories will be modified
   - Check for conflicts with existing locks — if conflict found, STOP and warn

5. **Update `docs/dev-log.md`**:
   - Add row to Active Tasks table with: Developer name, Task ID, description, branch name, today's date
   - Add rows to File Locks table for each locked file/directory

6. **Create git branch**:
   - Branch name format: `feature/{task-id}-{short-description}`
   - Run: `git checkout -b feature/{branch-name}`

7. **Confirm** — show the user what was claimed and locked:
```
TASK CLAIMED
============
Task: [ID] — [description]
Developer: [name]
Branch: feature/[branch-name]

Files Locked:
  - [file/dir 1]
  - [file/dir 2]

Next: Start implementing. When done, use /complete-task [task-id]
```
