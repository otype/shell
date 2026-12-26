# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A pluggable ZSH configuration ("dotfiles") repo, intended to be cloned to `~/.shell` and symlinked into `$HOME` (`~/.zshenv`, `~/.zshrc`, `~/.zsh`, `~/.zprofile`). There is no build, lint, or test tooling — changes are verified by sourcing the shell files and checking behavior interactively.

## Architecture

Load order on shell startup (standard zsh startup file order):

1. **`zshenv`** — sourced for every shell. Iterates `zsh/env-enabled/*` and sources each file, then de-duplicates `$PATH`.
2. **`zprofile`** — sourced for login shells. Sets `KEYTIMEOUT`, locale (`en_US.UTF-8`), `$PAGER`, and appends `~/bin` and `~/.local/bin` to `$PATH` if they exist.
3. **`zshrc`** — sourced for interactive shells. Sets history size/file (`HISTSIZE`, `SAVEHIST`, `HISTFILE`) and adds `~/.zsh/completions` to `fpath`, both before Oh My Zsh (which runs `compinit` itself, so there is no second `compinit`). Configures Oh My Zsh (theme, plugins), sources `$ZSH/oh-my-zsh.sh`, then sources `zsh/zshoptions` (extra history options) so they override Oh My Zsh's.

### `zsh/env-available/` vs `zsh/env-enabled/`

This is the core plugin mechanism:

- `zsh/env-available/zshenv-<tool>` — one config file per tool/SDK (Android SDK, Docker, Emacs, Git, Goenv, powerline, pyenv, rbenv, Rust, tilix, etc.). Many check that a binary or directory exists before exporting `PATH`/env vars or defining aliases, but not all of them (see Conventions).
- `zsh/env-enabled/` — contains **symlinks** to files in `env-available/`. Only files linked here get sourced by `zshenv`. This mirrors the Apache/nginx `sites-available`/`sites-enabled` pattern.

To add a new tool config: create `zsh/env-available/zshenv-<name>`, following the existing files' pattern of guarding all logic with existence checks (`command -v`, `[[ -d ... ]]`, etc.) so the config is a no-op on machines without that tool. To enable it, symlink it into `zsh/env-enabled/`:

```console
$ cd zsh/env-enabled && ln -nsf ../env-available/zshenv-<name>
```

### Theme

`themes/otype.zsh-theme` is an Oh My Zsh theme. It defines per-language version-detection functions (each guarded by checking the binary exists *and* a marker file like `go.mod`/`Cargo.toml`/`package.json` is present in the cwd) and assembles the prompt (`PROMPT`/`RPROMPT`) from git status plus detected language versions.

### Installer

`bin/install.sh` is the one-shot installer fetched via curl. It clones this repo to `$SHELL_ROOT` (default `~/.shell`), refuses to run if that directory already exists, moves existing non-symlink `~/.zshenv`/`~/.zshrc`/`~/.zsh`/`~/.zprofile` to `<name>.bak-<timestamp>`, and symlinks `zshenv`/`zshrc`/`zsh`/`zprofile` into `$HOME`, plus the theme into `~/.oh-my-zsh/themes/` if Oh My Zsh is present (an existing theme with different content is moved to `.bak-<timestamp>` first).

## Conventions

- New `env-available` configs must be self-guarding (safe to source even when the tool it configures isn't installed). Not every existing one is, so read a config before enabling it:
  - no existence check: `docker`, `podman`, `awsume`, `flutter`; also `emacs`, `git` and `elixir` set variables or aliases without one
  - partly guarded: `asdf` (`fpath` line), `rbenv` (aliases), `tilix` (aliases and the VTE script)
- `$PATH` de-duplication happens once, centrally, in `zshenv` — don't add per-file dedup logic.
