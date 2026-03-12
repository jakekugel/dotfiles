# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A personal dotfiles collection for bash, zsh, vim, and SSH configuration. The repo is cloned to `~/.dotfiles` and symlinks are created into the home directory via `make install`.

## Installation

```sh
# Clone and install
git clone git@github.com:jakekugel/dotfiles.git .dotfiles
(cd .dotfiles && make)

# Fix SSH config permissions after git pull (required — git resets file permissions)
make ssh

# Pull latest and fix SSH permissions
make pull
```

The `make install` target creates symlinks from `~` pointing into `~/.dotfiles/`. The SSH config symlink requires `chmod 600` to satisfy SSH's strict permission checks; `make ssh` handles this.

## Structure

- `bash/` — `.bash_profile`, `.bashrc`, `.git-completion.bash`, `.curl-format`
- `zsh/` — `.zshrc`, `.hushlogin`
- `vim/` — `.vimrc`
- `ssh/` — `config` (template with example host stanza)

## Key Behaviors

**Shell configs** support local overrides via `~/.bashrc.local` and `~/.zshrc.local` (sourced at the end if they exist) — use these for machine-specific settings that shouldn't be committed.

**Zsh prompt** shows git branch with staged (`+`) and unstaged (`!`) change indicators, and a `√` / `?` success/failure indicator.

**Autocorrect** is disabled for `git` and `gcloud` subcommands in zsh (they have their own completion that conflicts with zsh's `CORRECT_ALL`).

## Git Config (from README)

When setting up a new machine, run:

```sh
git config --global user.name "Jake Kugel"
git config --global user.email jake_kugel@yahoo.com
git config --global pull.rebase true
git config --global core.autocrlf input
git config --global init.defaultBranch main
```
