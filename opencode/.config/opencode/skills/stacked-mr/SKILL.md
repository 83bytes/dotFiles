---
name: stacked-mr
description: GitLab MR planning and delivery with one MR for small changes, linked or stacked MRs for large changes, and pre-commit review.
---

# Small, linked MRs

## Scope gate

- One coherent change per MR, with its own review question and verification.
- Small, coherent change: one MR targeting the normal base, one dedicated worktree, no stack.
- Large change: split into small MRs. Size criteria: repository limits first; otherwise, separate concerns or distinct review and verification passes.
- Unclear size, split, or dependencies: user clarification before choosing an MR structure or creating worktrees.
- No oversized fallback MR. No arbitrary file-count splits or tests separated from the behavior they cover.
- Large change / independent slices: separate branches targeting the normal base, with cross-links for related work.
- Large change / dependent slices only: stack in dependency order. First MR targets the normal base; each child targets its immediate parent branch.
- Before implementation: proposed MR scope or split, branch targets, dependency order if applicable, and verification per MR.

## Worktrees

- One dedicated Git worktree per MR, including a standalone MR. No branch switching in the user's worktree.
- Path: `~/workspace/<repo>-<EPT-ticket>-<slice>`. Missing ticket ID: clarification before worktree creation.
- Independent slice or stack root: fresh remote base. Dependent slice: reviewed, committed parent tip. No copying uncommitted parent changes into a child.
- Existing worktrees and unrelated changes: preservation.

## Pre-commit gate

- Per slice: load `review-map`; inspect the exact proposed diff against its actual base.
- Open changed files in VS Code. Share the absolute worktree path, diff, and review map in chat.
- Stop before commit. Explicit approval for this slice and diff required; material changes after review require an updated map and renewed approval.
- Separate explicit approval before push or history rewrite. No force push without approval.

## Delivery

- Required repository review before MR. For publication: `gitlab-glab` and `rebased-mr-create`, with the actual target for each layer. Never default a child to the normal base while its parent is open.
- Verification before publication: each MR diff contains only its slice. Scope drift or unrelated changes: stop.
- Publication order: parents before children. MR descriptions: parent/child links, review and merge order, scope, verification.
- After parent merge: verify the child diff against its next target, especially after squash merges. Retarget only after parent changes disappear from the child diff; approval before any history rewrite.
