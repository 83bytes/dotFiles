# Dotfiles

Personal dotfiles managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Structure

Each top-level directory is a stow package. Stow creates symlinks that mirror the package's internal directory structure relative to the target (usually `$HOME`).

| Package | Target | Contents | Install |
|---------|--------|----------|---------|
| `agents` | `~/.agents/` | Shared `AGENTS.md` for LLM coding agents | `make agents` |
| `config` | `~/.config/` | i3, kitty, fish | `make config` |
| `emacs` | `~/` | `.emacs.d/` | `make emacs` |
| `gitconfig` | `~/` | `.gitconfig` | `make gitconfig` |
| `nvim` | `~/.config/nvim/` | Neovim configuration | `make nvim` |
| `opencode` | `~/.config/opencode/` | OpenCode config, commands, skills | `make opencode` |
| `scripts` | `~/work_space/scripts/` | Utility scripts (special target path) | `make scripts` |
| `tmux` | `~/` | `.tmux.conf` | `make tmux` |
| `vim` | `~/` | `.vimrc` | `make vim` |
| `xbindkeys` | `~/` | `.xbindkeysrc` | `make xbindkeys` |
| `Xwin` | `~/` | X11 config | `make Xwin` |
| `zsh` | `~/` | `.zshrc`, `.zshenv` | `make zsh` |

### Agent commands

The `agents` package contains shared LLM coding-agent instructions. OpenCode-specific commands and skills live in `~/.config/opencode/`.

- **`agents/.agents/AGENTS.md`** -- shared global instructions (well-known locations, safety rules, git operations, specialized agent definitions).
- **`~/.config/opencode/commands/`** -- OpenCode slash commands in Markdown format (`$ARGUMENTS` for arguments)
- **`~/.config/opencode/skills/`** -- OpenCode workflow skills

OpenCode commands:

| Command | Description |
|---------|-------------|
| `/commit` | Structured commit with fixup detection, unstaged handling, show-diff-before-commit |
| `/init_work` | Create gameplan file for a work item, commit it, tell user to review |
| `/start_work` | Read gameplan, execute tasks, commit gameplan after each task, checkpoint with user |

## Usage

```bash
# Install everything
make install

# Install a single package
make vim

# Install OpenCode config and skills (opt-in)
make opencode

# Stow scripts (goes to ~/work_space/scripts/)
make scripts

# Remove all symlinks
make clean

# Remove a single package
make clean-vim

# Remove OpenCode config and skills
make clean-opencode
```

Or use stow directly:

```bash
stow -t $HOME <package>

# Examples
stow -t /home/sohom config
stow -t /home/sohom/work_space/scripts scripts
```

## Work laptop notes

The `opencode` package is **not installed automatically** on my work laptop. It is opt-in because the work machine has separate company-specific configuration. The dotfiles version contains generic commands and skills.

To install opencode on a personal machine:

```bash
make opencode
```
