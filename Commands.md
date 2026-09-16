GPush supports three main workflows:

```text
gp
gp <project> [commit message]
gp <command> <action> [arguments]
```

Use `gp help` for the built-in reference.

## Quick workflows

| Command | Purpose |
|---|---|
| `gp` | Open recent/favorite repository picker |
| `gp MyProject "message"` | Commit and safely synchronize/push changes |
| `gp repo status MyProject` | Inspect repository state |
| `gp project info MyProject` | Detect project type and metadata |
| `gp cache refresh` | Rescan configured repository roots |

Aliases can be used anywhere a project name is accepted.

---

## Repository

```text
gp repo status [project]
gp repo diff [project]
gp repo log [project]
gp repo open [project]
gp repo fetch [project]
gp repo pull [project]
gp repo sync [project]
```

If supported by the command, omit `[project]` to use the current Git repository.

---

## Branches

```text
gp branch list [project]
gp branch new <project> <branch>
gp branch switch <project> <branch>
gp branch delete <project> <branch>
gp branch prune <project>
```

`delete` uses Git's safe branch deletion. `prune` skips protected/current/unsafe branches.

---

## Tags and releases

```text
gp tag list [project]
gp tag create <project> <tag> [message]
gp tag push <project> <tag>
gp tag delete <project> <tag>
gp tag release <project> <tag> [message]
```

`tag release` performs stricter clean-tree and synchronization checks before publishing the tag.

---

## Remotes

```text
gp remote list [project]
gp remote add <project> <name> <url>
gp remote set-url <project> <name> <url>
gp remote remove <project> <name>
```

Changing or removing an existing remote requires confirmation.

---

## Stash

```text
gp stash push [project]
gp stash list [project]
gp stash pop [project]
```

`stash push` includes tracked and untracked changes.

---

## Repository cache

```text
gp cache list
gp cache refresh
gp cache add <path>
```

Use `cache refresh` after moving repositories or changing search roots.

---

## Configuration

```text
gp config show
gp config path
gp config doctor
gp config add <key> <value>
gp config remove <key> <value>
gp config set <key> <value>
gp config reset <key>
```

Short forms are also available:

```text
gp add <key> <value>
gp remove <key> <value>
gp set <key> <value>
gp reset <key>
```

Supported keys:

```text
search-root
protected-branch
ignored-directory
default-remote
large-file-threshold
```

See [[Configuration]].

---

## Aliases

```text
gp alias list
gp alias set <alias> <project>
gp alias remove <alias>
```

Example:

```text
gp alias set manager RSUManager
gp repo status manager
```

---

## Favorites and recent repositories

```text
gp favorite list
gp favorite add <project>
gp favorite remove <project>

gp fav list
gp recent
```

Favorites are pinned in the quick picker. Recent repositories are tracked automatically when writable runtime storage is available.

---

## Multiple repositories

```text
gp all status
gp all fetch
gp all sync
```

Bulk operations are conservative. Unsafe repositories are skipped instead of being forced into another state.

---

## Clone

```text
gp clone <url> [destination]
```

Clone is delegated to Git. Authentication and TLS behavior remain Git's responsibility.

---

## Project tools

```text
gp project info [project]
gp project build [project]
gp project test [project]
gp project run [project]
gp project open [project]
gp project shell [project]
```

GPush detects common project types and runs safe defaults when possible.

Examples include .NET, Rust, Node.js, Python and C/CMake projects.

---

## Self-update

```text
gp update check
gp update
gp update rollback
```

`update` installs the latest supported release and keeps a rollback backup.

---

## Completion

### Windows

```text
gp completion status
gp completion mode
gp completion mode memory
gp completion mode write
gp completion mode auto
gp completion mode off
```

`memory` is the default and activates automatically.

### Linux

```text
gp completion install
gp completion status
gp completion uninstall
```

The Linux installer normally installs Bash completion automatically.

---

## Useful workflow flags

```text
gp --dry-run <project> "message"
gp --no-push <project> "message"
gp --amend <project>
gp --undo <project>
gp --allow-protected <project> "message"
gp --sync --autostash <project>
gp --pull --autostash <project>
```

| Flag | Purpose |
|---|---|
| `--dry-run` | Preview the normal commit workflow |
| `--no-push` | Create a local commit without remote synchronization |
| `--amend` | Amend the latest safe local commit |
| `--undo` | Undo the latest safe unpushed commit while keeping changes staged |
| `--allow-protected` | Skip GPush's extra protected-branch confirmation |
| `--autostash` | Temporarily stash local changes during supported sync/pull workflows |

Legacy flags remain supported for compatibility. For the full list, run:

```text
gp help
```
