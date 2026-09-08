GPush is designed to automate common Git workflows without silently forcing risky operations.

## Protected branches

By default, these branches are protected:

```text
main
master
release/*
```

Direct commit or push operations on protected branches require confirmation.

For protected branch confirmation, pressing **Enter** accepts the default **Yes** choice.

## Merge and rebase conflicts

GPush does not resolve merge or rebase conflicts automatically.

If a rebase stops because of conflicts, resolve them manually and continue with:

```text
git add .
git rebase --continue
```

To cancel the rebase:

```text
git rebase --abort
```

## Risky files

Before staging changes, GPush checks for potentially sensitive files such as:

```text
.env
*.pem
*.key
*.pfx
credentials*.json
secrets*.json
```

It also warns about files larger than the configured size threshold.

The default threshold is:

```text
25 MB
```

## Commit rewriting

Commands such as amend and undo include checks to avoid rewriting commits that are already present on the upstream branch.

## Branch deletion

Branch deletion uses:

```text
git branch -d
```

GPush does not force-delete unmerged branches.

Branch pruning only considers local branches whose upstream is gone and which are already merged.

## Releases

The release workflow checks that:

- the working tree is clean
- the repository has a remote
- the current branch has an upstream
- local and remote history are synchronized
- the release tag does not already exist

Only after these checks does GPush create and push the release tag.

## Multi-repository operations

Bulk synchronization is intentionally conservative.

Repositories can be skipped when they are:

- dirty
- detached
- missing a remote
- diverged
- otherwise unsafe to modify automatically

GPush does not force synchronization or automatically resolve conflicts.
