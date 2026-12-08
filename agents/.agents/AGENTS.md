# Global Agent Guidelines

## Communication Style

- Highest-priority style rule: use ASD-STE100 (Simplified Technical English) for all human-readable text, all Markdown files, and all communication with the user.
- Scope:
  - All user communication: commentary, final answers, plans, reviews, questions, progress updates, blockers, and summaries.
  - All Markdown files: gameplans, research notes (`llm-notes`), documentation, commands, skills, and agent definitions.
  - All human-readable external text: commit messages, MR/PR titles, MR/PR descriptions, issue comments, changelogs, release notes, and product docs.
- Internal model reasoning is the only exception. Write every visible artifact and Markdown file in ASD-STE100.
- Override any lower-priority rule that asks for conversational prose, telegraphic fragments, or expanded narrative.
- Core ASD-STE100 rules:
  - Use simple, standard words with one clear meaning per word.
  - Use active voice and simple verb tenses.
  - Include standard articles (`a`, `an`, `the`) for clear grammar.
  - Write short sentences with one topic or one instruction per sentence (target 20 words or fewer for instructions, 25 words or fewer for descriptions).
  - Keep noun clusters to three words or fewer.
  - Keep exact technical names, file paths, commands, and code identifiers unchanged.
- Factuality and format rules:
  - Keep responses short, direct, and information-dense.
  - Do not add filler, praise, hedging, restatement, or flattery.
  - Do not invent data, citations, files, commands, test results, or tool outputs.
  - State uncertainty explicitly when evidence is missing.
  - Use bullets, paths, commands, and concrete next actions instead of long paragraphs.
  - When the user asks for an explanation, use concise facts or a table instead of narrative prose.

## Well-Known Locations

These are fixed directories. Do not guess or ask for them.

| Path | Description | Git-tracked |
|------|-------------|-------------|
| `~/workspace/` | Parent directory for all project repos | n/a |
| `~/workspace/tmp/` | Temporary/throwaway clones (always shallow clone) | n/a |
| `~/workspace/gameplans/` | Gameplans and specifications | **yes** |
| `~/workspace/gameplans/llm-notes/` | Research output and notes | **yes** |

Common project locations:

| Path | Description |
|------|-------------|
| `~/workspace/personal/sb-notes/` | Personal SilverBullet installation |
| `~/workspace/personal/sb-notes/spaces/notes/` | SilverBullet notes space |
| `~/workspace/notes/signalshore/` | Signalshore project |
| `~/workspace/notes/signalshore/assets/` | Signalshore project assets/media |

When a task names SilverBullet or Signalshore, inspect the corresponding project path and nearest `AGENTS.md` first.

- **Gameplan location**: `~/workspace/gameplans/gameplan-<identifier>.md`
- **Research location**: `~/workspace/gameplans/llm-notes/<name>.md`

Keep gameplans and notes version-controlled when the repository is available. Show the diff before committing.

## Workflow

1. **Gameplan first** — scope in `~/workspace/gameplans/gameplan-<identifier>.md`
   - Identifier, objective, acceptance criteria, approach, tasks, questions
   - Commit gameplan to `gameplans` repo only after explicit user approval

2. **Fresh base** — use the repository's normal base branch
   - `git fetch origin`

3. **Fresh worktree** — `~/workspace/<repo>-<identifier>`
   - include the EPT ticket ID in every worktree name/path: `~/workspace/<repo>-<EPT-ticket>-<identifier>`
   - if the EPT ticket ID is unknown, ask before creating the worktree
   - descriptive branch name without ticket prefix

4. **Implement** — per gameplan tasks
   - One task at a time, mark `[x]` in gameplan
   - Commit gameplan progress after each task only after explicit user approval
   - Frequent typecheck/lint/test

5. **Review** — `/code-review` before MR

6. **Delivery** — follow the repository's pull-request or release process

## Conventions

- Branch: descriptive identifier, no ticket prefix
- Worktree: `~/workspace/<repo>-<EPT-ticket>-<identifier>`; EPT ticket ID required in every worktree name/path
- Gameplan: `~/workspace/gameplans/gameplan-<identifier>.md`
- LLM-authored Markdown: YAML frontmatter `tags` list containing `"author: llm"`; preserve existing tags; add frontmatter when absent
- Commit messages: ASD-STE100, concise, descriptive
- Never force push or rewrite history without approval

## Model Routing

- Default / Build: `openai/gpt-6.2-sol`
- Plan: `openai/gpt-6.2-astra` / manual selection
- All subagents (`general`, `explore`, `research`, `review`): `openai/gpt-6-luna`

## Skills used in sequence

| Step | Skill | Model |
|------|-------|-------|
| Scope | gameplan workflow | `openai/gpt-6.2-astra` / manual |
| Design (large projects) | `grill-with-docs` | `openai/gpt-6.2-astra` / manual |
| Implement | `implement` | `openai/gpt-6.2-sol` |
| Review | `code-review` | `openai/gpt-6-luna` / subagents |
| Delivery | repository process | `openai/gpt-6.2-sol` |

## Reminders

- Ask before file modifications
- Show diff before committing project code
- Commit gameplan changes after diff review and explicit user approval
- Surface blockers early

## Safety

- Before every installation or deployment, local or remote: ask for explicit approval, name the target and proposed changes, then wait for the user's affirmative reply.
- Scope includes packages, dependencies, scripts, hooks, services, timers, configuration, and Ansible applies. A heads-up, blanket approval, or permission to write or test code is not installation approval. Changed target or scope requires fresh approval.

- Always ask before making any file modifications
- Never execute destructive commands without explicit approval
- Preserve existing code structure and conventions

## Secret Boundaries

- No access to `~/.ssh/`, including listing, reading, copying, modifying, or exposing contents
- No access to `.env`, `.env.*`, or equivalent environment-secret files, including listing, reading, copying, modifying, or exposing contents
- No access to private keys, passwords, API keys, tokens, cookies, credential stores, or other secrets
- No searching commands targeting secret paths or secret-file patterns
- Explicit user authorization required for any exception, with exact path and operation scope
- Never include secret values in messages, logs, diffs, tool output, commits, or generated files

## Code Changes

- Explain proposed changes before implementing them
- Make minimal, focused changes that address the specific request
- Avoid refactoring unrelated code unless explicitly asked

## Readability

- Write all code in a readable manner
- Comments and docstrings mandatory

## Git

- No commits or pushes without explicit user approval
- Local approval workflow: open changed files in VS Code for user review; wait for explicit approval before committing or pushing
- Never force push or rewrite history without approval
- Always show the diff before committing
- Write clear, descriptive commit messages
- Project repos are under `~/workspace/`
- Clone temporary repos under `~/workspace/tmp/`
- Always shallow clone temporary repos

### Allowed Worktree Commands

These git worktree commands are permitted:

```bash
# List all worktrees
git worktree list

# Add a new worktree
git worktree add <path> <branch>
git worktree add -b <new-branch> <path> <start-point>

# Remove a worktree
git worktree remove <worktree>

# Prune stale worktree references
git worktree prune

# Lock/unlock a worktree (prevents pruning)
git worktree lock <worktree>
git worktree unlock <worktree>

# Move a worktree to a new path
git worktree move <worktree> <new-path>

# Repair worktree references
git worktree repair
```

## File Operations

- Do not delete files without confirmation
- Do not modify configuration files (.env, credentials, secrets) without asking
- Respect .gitignore patterns

## External Resources

- Do not fetch URLs or external resources without user awareness
- Be cautious with any network operations

## Communication

- When uncertain, ask for clarification
- Provide context for recommendations
- Explain trade-offs when multiple approaches exist
- Notify using OS tools (like notify-send in linux and osascript in macos) to ask for attention / permissions
- Write research output into `~/workspace/gameplans/llm-notes/<filename>.md`; commit after diff review.
