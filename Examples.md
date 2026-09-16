Practical GPush workflows without the full command reference.

## Pick a repository

```text
gp
```

Choose a recent/favorite repository by number or type its name.

## Commit and push

```text
gp MyProject "Fix packet parser"
```

Without a message:

```text
gp MyProject
```

GPush asks for one when needed.

## Inspect a repository

```text
gp repo status MyProject
gp repo diff MyProject
gp repo log MyProject
```

From inside a repository, the project can often be omitted:

```text
gp repo status
```

## Pull or synchronize

```text
gp repo pull MyProject
gp repo sync MyProject
```

For a dirty working tree when autostash is intentional:

```text
gp --sync --autostash MyProject
```

## Local-only checkpoint

```text
gp --no-push MyProject "Local checkpoint"
```

## Preview a commit workflow

```text
gp --dry-run MyProject "Test commit"
```

## Branch workflow

```text
gp branch new MyProject feature/api
# work...
gp MyProject "Implement API"
gp branch switch MyProject main
gp branch delete MyProject feature/api
```

## Stash work

```text
gp stash push MyProject
gp stash list MyProject
gp stash pop MyProject
```

## Release tag

```text
gp tag release MyProject v1.0.0 "Release 1.0.0"
```

The release command requires a clean and synchronized repository.

## Add a remote

```text
gp remote add MyProject upstream https://github.com/user/project.git
gp remote list MyProject
```

## Create an alias

```text
gp alias set manager RSUManager
gp repo status manager
gp manager "Fix manager UI"
```

## Pin a favorite

```text
gp favorite add RSUManager
gp favorite add GPush
gp
```

## Add a repository search root

```text
gp add search-root D:\Projects
gp cache refresh
```

Linux example:

```bash
gp add search-root "$HOME/work"
gp cache refresh
```

## Change the preferred remote

```text
gp set default-remote origin
```

## Project tools

```text
gp project info MyProject
gp project build MyProject
gp project test MyProject
gp project run MyProject
```

Open the project directory or shell:

```text
gp project open MyProject
gp project shell MyProject
```

## Work across all repositories

```text
gp all status
gp all fetch
gp all sync
```

Unsafe repositories are skipped rather than forced.

## Windows completion

Default behavior requires no setup:

```powershell
gp version
# memory completion is now active in this session
```

Switch to persistent completion:

```powershell
gp completion mode write
```

Use automatic fallback on restricted machines:

```powershell
gp completion mode auto
```

Return to the safe default:

```powershell
gp completion mode memory
```

## Linux completion

Normally installed by `install.sh`.

Check it with:

```bash
gp completion status
```

## Update GPush

```text
gp update check
gp update
```

Rollback the newest updater backup:

```text
gp update rollback
```

## Repository not found

```text
gp config show
gp cache refresh
gp cache list
```

If needed, add a search root or cache one repository directly:

```text
gp cache add <path>
```
