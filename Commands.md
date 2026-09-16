GPush supports three ways to work:

```text
gp
gp <project> [commit message]
gp <command> <action> [arguments]
```

The command-based syntax is recommended for normal use. The original flag syntax is still supported for backward compatibility.

---

## Quick repository picker

Running GPush without arguments opens the quick repository picker:

```text
gp
```

The picker shows:

- up to 5 recently used repositories,
- favorite repositories,
- a numeric shortcut for each displayed repository,
- the option to type a repository name or partial name manually.

Repositories that are already shown in **Favorites** are not duplicated in **Recent**.

Example:

```text
Quick repositories

  Recent
  [1] GPush
  [2] RSUManager

  Favorites
  [3] Gateway

Project / number:
```

Enter the number or type a repository name.

---

## Classic shortcut

The classic GPush workflow remains available:

```text
gp MyProject "Fix packet parser"
```

This selects `MyProject`, performs the normal safety checks, stages the changes, creates the commit and continues with the configured synchronization/push workflow.

If the commit message is omitted:

```text
gp MyProject
```

GPush asks for it interactively when a commit is required.

You can also use an alias instead of the repository name:

```text
gp manager "Fix communication"
```

---

# Repository commands

Repository commands inspect or synchronize one repository.

```text
gp repo status [project]
gp repo diff [project]
gp repo log [project]
gp repo open [project]
gp repo fetch [project]
gp repo pull [project]
gp repo sync [project]
```

For commands that support it, omitting `[project]` allows GPush to use the current Git repository.

## `repo status`

```text
gp repo status MyProject
```

Shows the repository state, including information such as:

- current branch,
- remote,
- upstream,
- working-tree state,
- synchronization state.

Example from inside a repository:

```text
gp repo status
```

## `repo diff`

```text
gp repo diff MyProject
```

Shows local changes and diff statistics.

## `repo log`

```text
gp repo log MyProject
```

Shows the recent decorated Git history.

## `repo open`

```text
gp repo open MyProject
```

Opens the repository directory.

On Windows this uses File Explorer. On Linux the project/repository opening functionality uses the desktop opener where available.

## `repo fetch`

```text
gp repo fetch MyProject
```

Fetches the selected remote and prunes stale remote references.

## `repo pull`

```text
gp repo pull MyProject
```

Pulls remote changes using the GPush safe pull workflow without creating a new commit.

If the working tree is dirty, GPush does not silently hide the situation. The optional `--autostash` flag can be used with pull when appropriate:

```text
gp --pull --autostash MyProject
```

## `repo sync`

```text
gp repo sync MyProject
```

Synchronizes local and remote history without creating a commit.

GPush performs preflight checks before synchronization and refuses unsafe states such as unresolved conflicts or an active merge/rebase operation.

The legacy syntax can combine sync with automatic temporary stashing:

```text
gp --sync --autostash MyProject
```

---

# Branch commands

```text
gp branch list [project]
gp branch new <project> <branch>
gp branch switch <project> <branch>
gp branch delete <project> <branch>
gp branch prune <project>
```

Running only:

```text
gp branch
```

is equivalent to listing branches.

## `branch list`

```text
gp branch list MyProject
```

Lists local and remote branches.

## `branch new`

```text
gp branch new MyProject feature/api
```

Creates a new local branch and switches to it.

## `branch switch`

```text
gp branch switch MyProject main
```

Switches to an existing local branch.

## `branch delete`

```text
gp branch delete MyProject feature/old
```

Deletes a local branch using safe Git deletion.

GPush does not use force deletion for the normal branch-delete workflow.

## `branch prune`

```text
gp branch prune MyProject
```

Looks for local branches whose upstream is gone and removes only branches that pass the safety checks.

Current branches, protected branches and branches that are not safely merged are skipped.

---

# Tags and releases

```text
gp tag list [project]
gp tag create <project> <tag> [message]
gp tag push <project> <tag>
gp tag delete <project> <tag>
gp tag release <project> <tag> [message]
```

Running only:

```text
gp tag
```

lists tags.

## `tag list`

```text
gp tag list MyProject
```

Lists repository tags, ordered by creation date.

## `tag create`

```text
gp tag create MyProject v1.2.0
```

Creates an annotated tag at `HEAD`.

A custom annotation can also be supplied:

```text
gp tag create MyProject v1.2.0 "Release 1.2.0"
```

If no message is supplied, GPush generates a release-style message from the tag name.

## `tag push`

```text
gp tag push MyProject v1.2.0
```

Pushes one existing local tag to the selected remote.

## `tag delete`

```text
gp tag delete MyProject v1.2.0
```

Deletes the local tag.

This does not automatically delete the corresponding remote tag.

## `tag release`

```text
gp tag release MyProject v1.2.0 "Release 1.2.0"
```

The release workflow performs additional checks before creating and pushing the tag.

Among other checks, the repository must have a clean working tree and the current branch must be synchronized with its upstream. GPush also checks that the release tag does not already exist and asks for confirmation before the final release operation.

If pushing the newly created release tag fails, GPush removes the local tag created by that failed release attempt.

---

# Remote commands

```text
gp remote list [project]
gp remote add <project> <name> <url>
gp remote set-url <project> <name> <url>
gp remote remove <project> <name>
```

Running only:

```text
gp remote
```

lists remotes.

## List remotes

```text
gp remote list MyProject
```

Displays configured remotes and their URLs.

## Add a remote

```text
gp remote add MyProject upstream https://github.com/user/project.git
```

## Change a remote URL

```text
gp remote set-url MyProject origin https://github.com/user/project.git
```

GPush asks for confirmation before changing an existing remote URL.

## Remove a remote

```text
gp remote remove MyProject upstream
```

GPush asks for confirmation before removing the remote.

---

# Stash commands

```text
gp stash push [project]
gp stash list [project]
gp stash pop [project]
```

Running only:

```text
gp stash
```

shows the stash list.

## `stash push`

```text
gp stash push MyProject
```

Stashes tracked and untracked changes.

## `stash list`

```text
gp stash list MyProject
```

Shows existing stash entries.

## `stash pop`

```text
gp stash pop MyProject
```

Applies and removes the newest stash entry.

---

# Repository cache

GPush keeps a repository cache so it does not have to scan all configured search roots on every command.

```text
gp cache list
gp cache refresh
gp cache add <path>
```

## `cache list`

```text
gp cache list
```

Lists repositories currently known to GPush.

## `cache refresh`

```text
gp cache refresh
```

Rescans configured search roots and rebuilds the repository cache.

This is useful after adding, deleting or moving repositories.

## `cache add`

```text
gp cache add .
```

Adds an existing Git repository to the cache manually.

You can also provide another repository path:

```text
gp cache add C:\Projects\MyProject
```

---

# Configuration

```text
gp config show
gp config path
gp config doctor
```

Running:

```text
gp config
```

shows the effective configuration.

## `config show`

```text
gp config show
```

Shows active settings such as:

- search roots,
- ignored directories,
- protected branch patterns,
- large-file threshold,
- preferred remote,
- aliases,
- favorites.

## `config path`

```text
gp config path
```

Shows the location of the GPush configuration file.

## `config doctor`

```text
gp config doctor
```

Runs diagnostics for the local GPush installation.

The Windows implementation checks items including:

- configuration validity,
- search roots,
- Git availability,
- Git user configuration,
- GPush data directory,
- repository cache,
- SSH availability and common SSH keys,
- current repository remote information when available.

Use this command when GPush is installed correctly but repository discovery or Git integration does not behave as expected.

---

# Aliases

Aliases provide short names for repositories.

```text
gp alias list
gp alias set <alias> <project>
gp alias remove <alias>
```

## Create an alias

```text
gp alias set manager RSUManager
```

The alias can then be used anywhere a repository name is accepted:

```text
gp manager "Fix communication"
gp repo status manager
gp branch list manager
```

## List aliases

```text
gp alias list
```

## Remove an alias

```text
gp alias remove manager
```

---

# Favorites

Favorites are repositories you want to keep permanently available in the quick picker.

```text
gp favorite list
gp favorite add <project>
gp favorite remove <project>
```

The shorter `fav` alias is also supported:

```text
gp fav list
gp fav add MyProject
gp fav remove MyProject
```

You can also list favorites with:

```text
gp favorites
```

## Add a favorite

```text
gp favorite add RSUManager
```

## Remove a favorite

```text
gp favorite remove RSUManager
```

## List favorites

```text
gp favorite list
```

Favorites are shown separately from recent repositories when running:

```text
gp
```

---

# Recent repositories

```text
gp recent
```

Shows recently used repositories.

Recent repositories are also used by the quick repository picker. The picker displays up to five recent repositories before the Favorites section.

---

# Multiple repositories

The `all` command works across discovered repositories.

```text
gp all status
gp all fetch
gp all sync
```

Running:

```text
gp all
```

shows the multi-repository status view.

## `all status`

```text
gp all status
```

Shows repository state across the discovered repository set.

## `all fetch`

```text
gp all fetch
```

Fetches repository state across multiple repositories.

## `all sync`

```text
gp all sync
```

Performs conservative synchronization across repositories.

Repositories in unsafe states are skipped rather than forcefully modified. GPush does not automatically resolve conflicts or aggressively rewrite repository history during bulk synchronization.

---

# Clone

```text
gp clone <url>
gp clone <url> <destination>
```

Examples:

```text
gp clone git@github.com:user/project.git
```

```text
gp clone https://github.com/user/project.git C:\Projects\project
```

After a successful clone, the repository can be added to GPush's normal repository workflow.

---

# Project tools

GPush can detect common project types and run basic project tasks.

```text
gp project info [project]
gp project build [project]
gp project test [project]
gp project run [project]
gp project open [project]
gp project shell [project]
```

If `[project]` is omitted, GPush tries to use the current Git repository.

Supported project detection includes:

- Rust (`Cargo.toml`)
- .NET (`.sln` / `.csproj`)
- Node.js (`package.json`)
- Python (`pyproject.toml` / `requirements.txt`)
- C/C++ with CMake (`CMakeLists.txt`)

## `project info`

```text
gp project info MyProject
```

Shows the detected project type, manifest and Git branch.

## `project build`

```text
gp project build MyProject
```

Uses the detected toolchain.

Examples of the underlying tools include Cargo, `dotnet`, the detected Node package manager, Python tooling and CMake.

## `project test`

```text
gp project test MyProject
```

Runs the default test workflow supported for the detected project type.

## `project run`

```text
gp project run MyProject
```

Runs the project only when GPush has a safe default for that project type.

For example, generic CMake projects do not have an automatically guessed executable.

## `project open`

```text
gp project open MyProject
```

Opens the project directory.

## `project shell`

```text
gp project shell MyProject
```

Opens a shell in the selected project directory.

Windows opens PowerShell. Linux starts an interactive shell in the project directory.

---

# Self-update

GPush includes a release-based self-update workflow.

```text
gp update check
gp update
gp update install
gp update rollback
```

## Check for updates

```text
gp update check
```

Checks the latest stable GitHub Release and compares it with the installed GPush version.

## Install an update

```text
gp update
```

or:

```text
gp update install
```

Downloads the platform package from the latest stable release, validates the package and creates a local rollback backup before replacing the installed GPush launcher.

When a matching SHA-256 asset is published, GPush can verify the downloaded package against it.

User configuration, repository cache, aliases, favorites and recent repository data are kept separately from the installed launcher.

## Roll back

```text
gp update rollback
```

Restores the newest local GPush backup created by the updater.

---

# Commit workflow options

The classic workflow can be modified with several flags.

## Dry run

```text
gp --dry-run MyProject "Test commit"
```

Previews the normal add/commit/push workflow without changing Git state.

`--dry-run` is not supported with operations such as tag/release, amend, undo or branch-changing operations.

## Local commit without push

```text
gp --no-push MyProject "Local checkpoint"
```

Creates the local commit without the normal remote synchronization/push part of the workflow.

`--no-push` cannot be combined with pull, sync, tag/release, amend, undo or branch-changing operations.

## Amend

```text
gp --amend MyProject
```

Amends the latest local commit using GPush's safety checks.

## Undo

```text
gp --undo MyProject
```

Undoes the latest unpushed commit while keeping its changes staged.

## Protected branches

```text
gp --allow-protected MyProject "Commit message"
```

Skips the normal protected-branch confirmation.

Use this only when you intentionally want to perform the operation on a protected branch.

## Risky files

```text
gp --allow-risky-files MyProject "Commit message"
```

Skips the additional confirmation for files detected by GPush's sensitive/large-file checks.

---

# Line-ending renormalization

> **Windows PowerShell implementation**

The Windows version currently exposes:

```text
gp --renormalize MyProject
```

This runs the GPush renormalization workflow around:

```text
git add --renormalize .
```

It is intended for repositories using `.gitattributes`, for example after changing line-ending rules.

The command stages renormalized changes; review them with Git before committing.

---

# Classic options

The original option-based interface remains supported.

## General

```text
gp -h
gp --help

gp -v
gp --version
```

Use `--` to stop GPush option parsing when a following value begins with `-`.

## Repository discovery

```text
gp -l
gp --list

gp -r
gp --refresh

gp --add <path>
gp --cached
gp --recent
gp --open MyProject
gp --clone <url> [destination]
```

## Repository state and synchronization

```text
gp -s MyProject
gp --status MyProject
gp --diff MyProject
gp --log MyProject
gp --fetch MyProject
gp --pull MyProject
gp --sync MyProject
gp --autostash MyProject
```

`--autostash` is valid only together with `--pull` or `--sync`.

## Branches

```text
gp --branches MyProject
gp --branch-new MyProject feature/api
gp --branch-switch MyProject main
gp --branch-delete MyProject feature/old
gp --prune-branches MyProject
```

## Tags and releases

```text
gp --tags MyProject
gp --tag MyProject v1.0.0 "Release 1.0.0"
gp --tag-push MyProject v1.0.0
gp --tag-delete MyProject v1.0.0
gp --release MyProject v1.0.0 "Release 1.0.0"
```

## Remotes and stash

```text
gp --remotes MyProject
gp --remote-add MyProject upstream <url>
gp --remote-set-url MyProject origin <url>
gp --remote-remove MyProject upstream

gp --stash MyProject
gp --stash-list MyProject
gp --stash-pop MyProject
```

## Aliases and favorites

```text
gp --aliases
gp --alias-set manager MyProject
gp --alias-remove manager

gp --favorite MyProject
gp --unfavorite MyProject
gp --favorites
```

## Configuration and tools

```text
gp --config
gp --config-path
gp --doctor

gp --project info MyProject
gp --project build MyProject

gp --update check
gp --update install
gp --update rollback
```

---

# Command defaults

Several command groups have a useful default action when the action is omitted:

| Command | Default |
|---|---|
| `gp repo` | repository status |
| `gp branch` | branch list |
| `gp tag` | tag list |
| `gp remote` | remote list |
| `gp stash` | stash list |
| `gp cache` | repository list |
| `gp config` | show configuration |
| `gp alias` | list aliases |
| `gp favorite` | list favorites |
| `gp fav` | list favorites |
| `gp favorites` | list favorites |
| `gp all` | multi-repository status |
| `gp update` | install latest available stable update |

---

# Safety behavior

GPush intentionally avoids silently fixing dangerous Git states.

Before normal repository-changing workflows it can check for conditions such as:

- active merge,
- active rebase,
- active cherry-pick,
- active revert,
- unresolved Git conflicts,
- protected branch operations,
- dirty working tree where a clean state is required,
- remote/upstream synchronization state,
- risky or unusually large files.

If an unresolved Git conflict exists, resolve it with normal Git tools before retrying GPush.

GPush does not treat normal Git stderr warnings, such as Windows LF/CRLF conversion warnings, as unresolved merge conflicts.

---

# Help and version

```text
gp help
gp version
```

Equivalent classic options:

```text
gp --help
gp --version
```

Use:

```text
gp --help
```

for the built-in command summary available in your installed version.
