GPush automates routine Git work, but stops when repository state requires a human decision.

## What GPush checks

Before repository-changing operations, GPush can check:

- valid Git repository
- current branch
- merge/rebase/cherry-pick/revert state
- unresolved conflicts
- working-tree state
- remote and upstream configuration
- local/remote synchronization
- protected branches
- risky or large files

If a required check fails, GPush stops before the risky step.

## Protected branches

Default protected patterns:

```text
main
master
release/*
```

GPush can ask for extra confirmation before direct work on these branches.

Intentional bypass of GPush's extra confirmation:

```text
gp --allow-protected MyProject "Release fix"
```

This does **not** disable protection configured on GitHub/GitLab/etc.

## Conflicts and interrupted Git operations

GPush does not automatically resolve:

- merge conflicts
- rebase conflicts
- cherry-pick conflicts
- revert conflicts

Inspect the repository with:

```text
git status
```

Resolve the Git operation manually, then rerun GPush.

Common commands:

```text
git rebase --continue
git rebase --abort
git cherry-pick --continue
git cherry-pick --abort
git revert --continue
git revert --abort
```

## No automatic force push

Normal GPush workflows do not silently overwrite remote history with force push.

If local and remote history diverge, GPush prefers to stop and let you decide how to reconcile them.

## Safe branch deletion

Normal branch deletion uses Git's safe delete behavior and avoids force-deleting unmerged work.

```text
gp branch delete MyProject feature/old
```

`gp branch prune` also skips current, protected and unsafe branches.

## Large and risky files

The default large-file warning threshold is **25 MB**.

Change it with:

```text
gp set large-file-threshold 50
```

GPush warnings do not replace `.gitignore`, Git LFS or secret-scanning tools.

## Dry run

Preview the normal commit workflow:

```text
gp --dry-run MyProject "Test commit"
```

## Autostash

Supported synchronization workflows can temporarily stash local changes:

```text
gp --sync --autostash MyProject
gp --pull --autostash MyProject
```

If reapplying the stash creates conflicts, resolve them manually with Git.

## Releases

`gp tag release` is intentionally stricter than normal tag creation. It checks that the working tree is clean, upstream state is valid and the release tag is not already present before publishing it.

```text
gp tag release MyProject v1.0.0 "Release 1.0.0"
```

## Multi-repository operations

```text
gp all sync
```

Bulk synchronization skips repositories that are dirty, detached, diverged or otherwise unsafe. It does not reset repositories just to make the command succeed.

## Self-update

```text
gp update
gp update rollback
```

The updater keeps a rollback backup before replacing the launcher. User configuration is stored separately.

## When GPush stops

Use this sequence:

```text
git status
gp repo status <project>
```

Then resolve the underlying Git state manually. GPush is intentionally conservative when it cannot safely infer your intent.
