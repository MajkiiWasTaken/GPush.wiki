GPush supports both the classic shortcut syntax and the newer command-based syntax.

## Classic shortcut

Use a repository name followed by a commit message:

```text
gp MyProject "Fix packet parser"
```

If the commit message is omitted, GPush asks for it interactively:

```text
gp MyProject
```

## Repository

```text
gp repo status MyProject
gp repo diff MyProject
gp repo log MyProject
gp repo open MyProject
gp repo fetch MyProject
gp repo pull MyProject
gp repo sync MyProject
```

Most repository commands can also be used inside the current Git repository without specifying a project.

## Branches

```text
gp branch list MyProject
gp branch new MyProject feature/api
gp branch switch MyProject main
gp branch delete MyProject feature/old
gp branch prune MyProject
```

Branch deletion uses safe Git deletion and stale branch pruning only removes branches that are already merged.

## Tags and releases

```text
gp tag list MyProject
gp tag create MyProject v1.0.0
gp tag push MyProject v1.0.0
gp tag delete MyProject v1.0.0
gp tag release MyProject v1.0.0 "Release 1.0.0"
```

The release command performs additional checks before creating and pushing a tag.

## Remotes

```text
gp remote list MyProject
gp remote add MyProject upstream <url>
gp remote set-url MyProject origin <url>
gp remote remove MyProject upstream
```

## Stash

```text
gp stash push MyProject
gp stash list MyProject
gp stash pop MyProject
```

## Repository cache

```text
gp cache list
gp cache refresh
gp cache add .
```

## Configuration

```text
gp config show
gp config path
gp config doctor
```

## Aliases and favorites

```text
gp alias list
gp alias set manager MyProject
gp alias remove manager

gp favorite list
gp favorite add MyProject
gp favorite remove MyProject

gp recent
```

Aliases can be used instead of repository names:

```text
gp manager "Fix communication"
gp repo status manager
```

## Multiple repositories

```text
gp all status
gp all fetch
gp all sync
```

## Clone

```text
gp clone <url>
gp clone <url> <destination>
```

## Classic options

The original flag syntax remains supported:

```text
gp --status MyProject
gp --diff MyProject
gp --fetch MyProject
gp --pull MyProject
gp --sync MyProject
gp --branches MyProject
gp --tags MyProject
gp --all --fetch
gp --dry-run MyProject "Test commit"
gp --no-push MyProject "Local checkpoint"
```

Run:

```text
gp --help
```

for the complete list of commands and options.
