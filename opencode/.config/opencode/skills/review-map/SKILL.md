---
name: review-map
description: Human review walkthrough for local changes or an MR stack, with worktree paths, diff bases, reading order, and verification.
---

# Review map

## Evidence

- Read-only by default. No staging, commits, pushes, or file edits.
- Per slice: absolute worktree path, source branch, target branch, exact comparison base, and intended scope.
- Local review: `git status --short` and `git diff <base>` from the worktree. Include intended untracked files separately; `git diff <base>` omits them. Flag unrelated changes, not part of the proposed commit.
- Stack review: comparison against each slice's own base, not the trunk diff for every layer. Missing or stale base: explicit blocker, not a guessed comparison.
- Published review: MR link and actual source/target. Local and published diffs: separate when different.

## User walkthrough

- **Start here:** absolute worktree path, branch, base, one-line purpose, and exact diff command.
- **Review order:** one numbered entry per logical change, in reading order. Short, descriptive heading and verified `file:line` or `file:start–end` reference. Changed-side lines by default; base-side lines, labeled `base`, for deletion-only changes. No guessed line numbers.

  ```text
  1. <Short description of the change> — <file>:<line or range>
     Before: <Behavior at this slice’s comparison base.>
     After: <Actual behavior in the changed code.>
  ```

  Concrete behavior, not raw diff or intended behavior. Relevant conditions, edge cases, and regression coverage in `Before` / `After`; review questions under **Risk checks**.

- **Risk checks:** changed contracts, edge cases, compatibility, or rollout concerns relevant to this slice. No generic checklist.
- **Verification:** commands, observed results, and checks still pending. No assumed passes.
- **Stack order:** parent-first map with worktree/MR links, dependency, and target per slice. Separate entry for each slice.
- **Approval:** explicit slice and diff under review. Pre-commit mode: pending approval, no commit.
