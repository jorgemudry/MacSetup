# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MacSetup is a macOS automated setup and provisioning framework. It automates preparing a Mac before formatting (backups, git status checks) and setting up a fresh Mac after formatting (system preferences, software installation via Homebrew, config restore from Dropbox).

## Running

```bash
./start.sh     # Combined entry point — choose Backup or Setup
./backup.sh    # Pre-format: backup files, configs, check git changes
./setup.sh     # Post-format: install software, apply settings, restore configs
```

No build step — all scripts are interpreted bash. Two Claude Code skills are also available: `/mac-backup` and `/mac-setup` (defined in `.claude/commands/`).

## Architecture

```
start.sh                          # Combined entry point — choose Backup or Setup
backup.sh                         # Pre-format menu
setup.sh                          # Post-format menu
Brewfile                          # Declarative Homebrew manifest (brew bundle)
├── scripts/common.sh             # Shared utilities (colors, sudo, execute_command)
├── scripts/before/
│   ├── files_backup.sh           # Back up Downloads/Pictures via rsync
│   ├── config_backup.sh          # Config backup (stub)
│   ├── git_check.sh              # Scan dirs for uncommitted git changes
│   └── ready_format.sh           # Pre-format validation (stub)
└── scripts/after/
    ├── settings.sh               # Apply 70+ macOS defaults (UI, Finder, Dock, etc.)
    ├── software.sh               # Install Xcode CLT, Homebrew, Brewfile, NVM, Node.js, iTerm2, Oh My Zsh, Claude Code, Gemini CLI
    └── final_setup.sh            # Dropbox config restore, symlinks, SSH permissions
```

## Key Patterns

- **Entry guard**: Scripts under `scripts/` check `MACSETUP_MAIN=true` to ensure they're run from a menu script, not directly.
- **Non-interactive mode**: Setting `MACSETUP_NONINTERACTIVE=true` skips interactive prompts (used by Claude Code skills). Functions in `common.sh` branch on this variable for sudo checks, press-any-key, and reboot prompts.
- **`execute_command(description, cmd, verbose=false)`**: Central wrapper in `common.sh` that runs a command and prints a checkmark or cross. All task execution should use this.
- **Dropbox dependency**: `final_setup.sh` waits for Dropbox to sync config files from `~/Dropbox/Mackup/` and `~/Dropbox/Config/`, then creates symlinks to `$HOME`. The `REQUIRED_TARGETS` array defines what must be synced before proceeding.
- **Idempotent scripts**: All scripts detect existing installations and skip if already done.

## Conventions

- All scripts use bash (`#!/usr/bin/env bash`)
- `common.sh` uses `set -u -o pipefail` (no `-e`; errors are handled per-command via `execute_command`)
- Color output via ANSI codes defined in `common.sh` (RED, GREEN, YELLOW, BLUE, CYAN)
- Scripts marked as "stub" contain only placeholder structure
