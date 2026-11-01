---
name: start_work
description: Start working on a project using an existing gameplan file. Use when you need to start or resume implementation work on a task.
---

# Start Work Skill

Start implementation work on a project by reading the gameplan and coordinating tasks.

Read `~/workspace/gameplans/AGENTS.md` before editing. The gameplan is the single source of truth for status, tasks, blockers, decisions, and progress.

## Expected Arguments

This skill requires:
- **gameplan-identifier**: A project or task name (e.g., "refactor-auth-module")

If the identifier is not provided, list available gameplan files in `~/workspace/gameplans/` and ask the user to choose.

## Process

### 1. Locate and Read Gameplan

1. Parse the input to get the gameplan identifier.
2. Look for the gameplan file at `~/workspace/gameplans/gameplan-<identifier>.md`.
3. If not found, list available gameplan files in `~/workspace/gameplans/` and prompt the user.
4. Read and parse the gameplan file to extract:
   - Workspace path
   - Branch name
   - Objectives
   - Acceptance criteria
   - Tasks (with their completion status)
    - Open questions
    - Current status, milestones, blockers, decisions, and progress log

### 2. Validate Workspace

1. Verify the worktree exists at the specified workspace path.
2. If not, ask the user if they want to run `/init_workspace` first.
3. Check the worktree is on the correct branch using `git worktree list`.
4. Navigate to the workspace directory.

### 3. Understand Current State

1. Check git status for any uncommitted changes.
2. Review completed tasks in the gameplan.
3. Identify the next pending task(s) to work on.
4. If there are open questions marked as blockers, surface them to the user first.
5. Set status to `in-progress` when implementation begins and update the `Updated` date.

### 4. Execute Tasks

For each pending task in the gameplan:

1. **Select the next concrete unchecked task** and preserve existing task history.
2. **Analyze the task** -- understand what needs to be done.
3. **Research** relevant code sections, dependencies, architecture as needed.
4. **Implement the changes** following the proposed approach in the gameplan.
5. **Update the gameplan** (see section 5).
6. **Show the code diff** and commit code changes only after user approval.

### 5. Update Gameplan (after every completed task)

After completing **each task** (not just at the end), update the gameplan:

1. Mark completed tasks with `[x]`.
2. Update the `Updated` date.
3. Add an entry to the Progress Log with the date and a summary.
4. Update Notes, Decisions, Blockers, or Milestones when relevant.
5. Add new tasks if the scope expanded; mark dropped tasks `[-]`, never delete them.
6. If `~/workspace/gameplans/` is version-controlled, commit the gameplan file after diff review and user approval:
   ```bash
   cd ~/workspace/gameplans
   git add gameplan-<identifier>.md
   git commit -m "update gameplan-<identifier>: mark <task summary> complete"
   ```

This ensures the gameplan is always up to date and recoverable if a session is interrupted.

### 6. Checkpoint with User

At regular intervals or after significant progress:

1. Summarize what was accomplished.
2. Show updated task status.
3. Ask if the user wants to continue, pause, or adjust priorities.
4. If pausing, ensure the gameplan is fully updated for the next session.

## Important Notes

- Always verify with the user before making significant changes.
- Commit frequently with descriptive messages.
- **Commit the gameplan after every task completion, after approval, when version-controlled**.
- Keep the gameplan updated as the single source of truth.
- Surface blockers and open questions early.
- Mark `blocked` when progress cannot continue; record the dependency under Blockers.
- Before `complete`, verify success criteria and record remaining limitations or follow-up work.
- Write research output to `~/workspace/gameplans/llm-notes/` and commit after diff review.
