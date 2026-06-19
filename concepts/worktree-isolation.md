---
title: Git Worktree Isolation
created: 2026-04-10
updated: 2026-04-10
type: concept
tags: [git, worktree, isolation, parallel]
sources: [cli.py, hermes_cli/main.py, cli-config.yaml.example]
confidence: high

---

# Git Worktree Isolation

## Overview

Hermes supports using git worktree to implement **multiple agents operating on the same repository in parallel without conflicts**. Each agent session works in an independent worktree branch, with file modifications isolated from each other.

## Usage

```bash
hermes -w              # Create isolated worktree on startup
hermes --worktree      # Same as above
```

Or enable globally in config.yaml:
```yaml
worktree: true         # Automatically create worktree every time starting in a git repo
```

## How It Works

```text
hermes -w
    ↓
_setup_worktree()
    ↓
1. Detect if current directory is inside a git repo (error if not)
2. Create new worktree under .worktrees/ (git worktree add)
3. Create branch hermes/hermes-{8-char random ID}, based on HEAD
4. Automatically add .worktrees/ to .gitignore
5. Copy files listed in .worktreeinclude (gitignored but needed by agent)
6. Switch CWD to worktree directory
    ↓
Agent works in isolated environment
    ↓
Session ends → _cleanup_worktree()
    ↓
Deletes worktree directory + branch (git worktree remove + git branch -D)
```

## .worktreeinclude File

Some files are ignored by .gitignore but needed by the agent (e.g., `.env`, `node_modules`). Create `.worktreeinclude` in the project root:

```text
# One path per line, supports files and directories
.env
node_modules
```

- File: copied with `shutil.copy2`
- Directory: creates symlink (saves disk space)
- Path traversal protection: both source and target paths must be within their respective root directories

## Applicable Scenarios

- Multiple agents simultaneously modifying different parts of the same repository
- Protecting the main branch from experimental modifications
- Combined with multi-Profile usage (different Profile + different worktree = fully isolated parallel development)

## Related Pages

- [[configuration-and-profiles]] — Multi-Profile architecture
- [[multi-agent-architecture]] — Multi-Agent collaboration

## Key Source Code

- `cli.py` — `_setup_worktree()` / `_cleanup_worktree()`
- `hermes_cli/main.py` — `-w`/`--worktree` argument parsing
