This page contains a few common GPush workflows.

## Commit and push

Commit all local changes and safely push them:

```text
gp MyProject "Fix packet parser"
```

Without a commit message:

```text
gp MyProject
```

GPush asks for the message interactively.

## Repository status

```text
gp repo status MyProject
```

or from inside the repository:

```text
gp repo status
```

Classic syntax is still supported:

```text
gp --status MyProject
```

## Synchronize a repository

```text
gp repo sync MyProject
```

For a dirty working tree with temporary autostash:

```text
gp --sync --autostash MyProject
```

## Work with branches

Create a branch:

```text
gp branch new MyProject feature/api
```

Switch branches:

```text
gp branch switch MyProject main
```

Delete a merged branch:

```text
gp branch delete MyProject feature/old
```

Remove safe stale branches:

```text
gp branch prune MyProject
```

## Create a release

Create and push a checked release tag:

```text
gp tag release MyProject v1.0.0 "Release 1.0.0"
```

## Manage remotes

Add a remote:

```text
gp remote add MyProject upstream <url>
```

Change a remote URL:

```text
gp remote set-url MyProject origin <url>
```

Remove a remote:

```text
gp remote remove MyProject upstream
```

## Aliases

Create an alias:

```text
gp alias set manager MyProject
```

Then use it like a normal repository name:

```text
gp manager "Fix communication"
gp repo status manager
```

## Favorites and recent repositories

```text
gp favorite add MyProject
gp favorite list
gp recent
```

## Multiple repositories

Show status for all known repositories:

```text
gp all status
```

Fetch all repositories:

```text
gp all fetch
```

Safely synchronize all repositories:

```text
gp all sync
```

## Clone

Clone into the default search root:

```text
gp clone <url>
```

Clone into a specific destination:

```text
gp clone <url> <destination>
```

## Dry run

Preview a normal commit workflow without changing Git state:

```text
gp --dry-run MyProject "Test commit"
```

## Local-only commit

Create a commit without fetching or pushing:

```text
gp --no-push MyProject "Local checkpoint"
```

For all available commands and options:

```text
gp --help
```
