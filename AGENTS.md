# AGENTS.md

Guidance for AI coding agents working in this repository.

## Purpose

macOS dotfiles that bootstrap a new Mac: shell, editor, terminal, git, and AI-agent configuration, all symlinked from this repo. Provisioning is pure shell + Homebrew (no Nix, no Ansible).

## Commands

Run the setup scripts from the repo root, in order. Symlinks use `$PWD`-relative paths, so running elsewhere creates broken links.

```bash
./01-defaults.sh    # macOS system preferences
./02-homebrew.sh    # Homebrew, zsh dotfile symlinks, `brew bundle` from the Brewfile
./03-install.sh     # Non-brew steps: Claude Code installer, Touch ID for sudo (needs sudo, the user runs it)
./04-symlinks.sh    # Config symlinks (idempotent, `ln -sfn`)
./05-cleanup.sh     # Post-install manual reminders
```

- Packages: add them to `Brewfile`, never as `brew install` lines in scripts. Check with `brew bundle check --file=Brewfile`, list undeclared ones with `brew bundle cleanup --file=Brewfile`.
- Markdown: `dprint fmt` (config in `dprint.json`, prose is never hard-wrapped).
- Neovim plugins: update `neovim/lazy-lock.json` through `:Lazy update` / `:Lazy restore`, never by hand. A Claude Code hook (`protect-paths.sh`) blocks edits to it, to `*.lock`, and to `.env*`.

## Symlink map

`02-homebrew.sh` links `zsh/.zshrc`, `zsh/.zshenv`, `zsh/.zprofile` into `~`. `.zprofile` carries `brew shellenv` so it runs after macOS `path_helper` and reaches non-interactive login shells.

`04-symlinks.sh` links everything else. Adding a config file means adding a line there:

- `zsh/sheldon.toml` → `~/.config/sheldon/plugins.toml`
- `zsh/starship.toml` → `~/.config/starship.toml`
- `zsh/tmux.conf` → `~/.config/tmux/tmux.conf`
- `zsh/ripgreprc` → `~/.config/ripgrep/ripgreprc`
- `.editorconfig` → `~/.editorconfig`
- `neovim/` → `~/.config/nvim/`
- `git/.gitconfig`, `git/.gitignore_global`, `git/.tigrc` → `~/`
- `git/1password-agent.toml` → `~/.config/1Password/ssh/agent.toml`
- `ghostty/config` → `~/.config/ghostty/config`
- `mise/config.toml` → `~/.config/mise/config.toml`
- `ssh/config` → `~/.ssh/config`
- `docker/config.json` → `~/.docker/config.json`. Keep `credsStore: osxkeychain`, or `docker login` writes tokens into this tracked file.
- `llms/claude/{CLAUDE.md,settings.json,rules,output-styles,skills,scripts}` → `~/.claude/`

## Architecture notes

### Shell

- sheldon plugins (`zsh/sheldon.toml`), starship prompt, mise for runtimes (`mise/config.toml` pins global tool versions; Elixir and Ruby are handled per project).
- `.zshenv` sets prompt-prone variables (`BUILDKIT_PROGRESS`, `GIT_TERMINAL_PROMPT`, `GIT_SSH_COMMAND`) only on a tty and explicitly unsets them otherwise, so agent shells fail fast instead of hanging on a prompt. Keep that split when adding variables.

### Neovim

- lazy.nvim. `neovim/lua/config/` holds options, keymaps, autocmds; `neovim/lua/plugins/` holds one spec file per area. Leader `,`, local leader `\`.
- LSP uses the Neovim 0.11+ API (`vim.lsp.config()` / `vim.lsp.enable()`), not `lspconfig[server].setup()`. Servers are installed by mason-lspconfig and enabled in `plugins/completion.lua`; `plugins/lsp.lua` holds treesitter and lspsaga.
- mini.nvim suite for picker (not telescope), files, surround, pairs, comment, statusline. blink.cmp for completion.
- Claude Code integration: `coder/claudecode.nvim` (`plugins/claudecode.lua`), native `:terminal` provider, keymaps under `<leader>a`.
- The `neovim-lua-config` skill (`.claude/skills/neovim-lua-config/`) holds the conventions and anti-patterns. Read it before editing anything under `neovim/`.

### Terminal, tmux, git

- Ghostty and tmux share the OneDark palette and FiraCode Nerd Font 14. tmux prefix is `Ctrl-Q`, vi copy mode, splits on `=` / `-`.
- Commits are signed through the 1Password SSH agent (`gpg.format = ssh`). If signing fails, stop; never bypass it. Pull rebases, default branch `main`, delta as pager.

### Agent configuration (`llms/claude/`)

- User-level Claude Code config, not instructions for this repo. `settings.json` wires hooks and the status line to `scripts/`.
- `llms/claude/CLAUDE.md` and `output-styles/voice-and-format.md` are also pasted manually into Claude.ai user preferences; mention it when they change.
- `llms/claude/skills/` holds skills that stay out of the repo: externally managed ones are gitignored (`synced/`, `paseo*`, `.trash/`), and `sharing-articles/` is a local, untracked skill. Repo-owned skills go in `.claude/skills/`.

## Conventions

- OneDark theme and FiraCode Nerd Font everywhere (Ghostty, tmux, Neovim).
- 2-space indentation, LF, final newline (`.editorconfig`).
- Docker runs on Colima, not Docker Desktop.
