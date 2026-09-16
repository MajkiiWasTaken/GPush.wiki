GPush is designed to automate common Git workflows without silently forcing risky operations.

The general rule is simple:

> GPush may automate routine Git steps, but it should stop when repository state becomes ambiguous or dangerous.

This page explains the safety checks used by GPush and what to do when one of them stops an operation.

---

# Safety philosophy

GPush intentionally avoids workflows that silently:

- overwrite remote history,
- force-delete unmerged branches,
- resolve merge conflicts automatically,
- continue an interrupted rebase without user input,
- rewrite commits already present upstream,
- synchronize diverged repositories by force,
- delete remote release tags automatically.

When repository state is unclear, GPush prefers to stop and let Git remain the source of truth.

---

# Preflight checks

Before repository-changing operations, GPush performs preflight checks.

Depending on the command, these checks can include:

- whether the selected path is a Git repository,
- current branch,
- active merge,
- active rebase,
- active cherry-pick,
- active revert,
- unresolved conflicts,
- configured remote,
- upstream branch,
- working-tree state,
- local/remote synchronization,
- protected branch status,
- risky or large files.

Example output can look like:

```text
Preflight
  + Git working tree
  + Branch: main
  + No merge/rebase/cherry-pick/revert in progress
  + No unresolved conflicts
  + Remote: origin
  + Upstream: origin/main
```

If a required check fails, GPush stops before performing the dangerous part of the workflow.

---

# Protected branches

By default, these branches are protected:

```text
main
master
release/*
```

Protected branches are not blocked completely.

Instead, direct operations that can change repository history require additional confirmation.

Typical examples include direct commit/push workflows on `main` or `master`.

---

## Confirmation behavior

When GPush asks for protected-branch confirmation, pressing **Enter** accepts the default **Yes** choice.

Example:

```text
Continue on protected branch 'main'? [Y/n]
```

Pressing:

```text
Enter
```

means yes.

To cancel:

```text
n
```

---

## Bypassing protected-branch confirmation

When the operation is intentional:

```text
gp --allow-protected MyProject "Release fix"
```

This disables the extra GPush confirmation for that workflow.

It does not disable branch protection on GitHub, GitLab or another Git server.

Use it only when you intentionally want to operate directly on the protected branch.

---

# Merge and rebase state

GPush does not attempt to automatically finish or repair interrupted Git operations.

It checks for active operations such as:

- merge,
- rebase,
- cherry-pick,
- revert.

If one is in progress, GPush stops.

---

# Rebase conflicts

If a rebase stops because of conflicts:

```text
git status
```

Resolve the affected files manually.

Then stage them:

```text
git add .
```

Continue:

```text
git rebase --continue
```

Repeat until Git completes the rebase.

---

## Cancel a rebase

```text
git rebase --abort
```

After Git returns to a normal repository state, retry the GPush command.

---

# Merge conflicts

If a merge contains conflicts:

```text
git status
```

Resolve each conflicted file manually.

Then:

```text
git add .
```

and continue or commit the merge using normal Git commands.

GPush intentionally does not choose which side of a conflict should win.

---

# Cherry-pick conflicts

When a cherry-pick is interrupted:

```text
git status
```

Resolve the files and stage them:

```text
git add .
```

Then continue:

```text
git cherry-pick --continue
```

Or cancel:

```text
git cherry-pick --abort
```

---

# Revert conflicts

For an interrupted revert:

```text
git status
```

Resolve and stage the changes:

```text
git add .
```

Continue:

```text
git revert --continue
```

Cancel:

```text
git revert --abort
```

---

# Unresolved conflict detection

GPush checks Git's unmerged-file state.

A direct Git equivalent is:

```text
git diff --name-only --diff-filter=U
```

If this command returns filenames, GPush treats them as unresolved conflicts and stops.

Example:

```text
src/main.rs
src/config.rs
```

Resolve those files before retrying the GPush operation.

---

# LF / CRLF warnings are not conflicts

On Windows, Git can print warnings such as:

```text
warning: in the working copy of 'windows/gp.ps1',
LF will be replaced by CRLF the next time Git touches it
```

This is a line-ending warning.

It is not an unresolved merge conflict.

Current GPush conflict detection only treats actual unmerged files as conflicts and does not interpret normal stderr warnings as conflict filenames.

---

# Risky files

Before staging changes, GPush can check for filenames that may contain credentials or other sensitive information.

Examples include:

```text
.env
*.pem
*.key
*.pfx
credentials*.json
secrets*.json
```

The purpose of this check is to catch accidental commits before the files enter Git history.

---

## When a risky file warning appears

First review the changed files:

```text
git status
```

If the file should not be committed, remove it from staging or add the appropriate rule to `.gitignore`.

If the file is intentional and safe to commit, the classic workflow supports:

```text
gp --allow-risky-files MyProject "Add required file"
```

Do not use this flag just to silence an unexpected warning.

---

# Large files

GPush also warns about files above the configured size threshold.

Default:

```text
25 MB
```

This can catch accidentally staged:

- archives,
- binaries,
- firmware images,
- databases,
- build outputs,
- generated files,
- media files.

---

## Configuring the threshold

Windows example:

```json
"largeFileThresholdMB": 50
```

Linux example:

```text
large_file_mb=50
```

The threshold is a GPush warning threshold.

It is not a Git hard limit.

---

# `.gitignore` still matters

GPush safety checks do not replace `.gitignore`.

Generated or local-only content should still be excluded normally.

Example:

```gitignore
.env
target/
bin/
obj/
node_modules/
*.log
```

GPush acts as an additional safety layer, not a replacement for repository hygiene.

---

# Commit rewriting

Commands that rewrite commits receive additional safety checks.

The two main examples are:

```text
gp --amend MyProject
gp --undo MyProject
```

---

# Amend safety

Amending rewrites the latest commit.

GPush checks whether rewriting the latest commit would be unsafe, particularly when that commit is already represented on the upstream branch.

This reduces the chance of accidentally rewriting published history.

---

# Undo safety

Undo is intended for the latest local commit that has not been pushed upstream.

Example:

```text
gp --undo MyProject
```

The changes remain staged so they can be modified or recommitted.

GPush avoids using this workflow to rewrite a commit that is already present upstream.

---

# No force push

Normal GPush workflows do not rely on:

```text
git push --force
```

to make synchronization succeed.

If local and remote histories diverge in a way that requires a deliberate history rewrite, GPush stops instead of forcing the remote into the local state.

---

# Branch deletion

Normal branch deletion uses:

```text
git branch -d
```

This is Git's safe delete operation.

It refuses to delete an unmerged branch.

GPush does not replace this with:

```text
git branch -D
```

for the standard branch-delete workflow.

---

# Protected branches and deletion

Current branches and protected branches are excluded from unsafe pruning/deletion paths.

The default protected patterns are:

```text
main
master
release/*
```

---

# Stale branch pruning

The pruning command:

```text
gp branch prune MyProject
```

only considers local branches whose configured upstream is gone.

A branch must also pass additional safety checks before deletion.

Branches are skipped when they are:

- the current branch,
- protected,
- not safely merged,
- otherwise unsuitable for automatic deletion.

---

# Remote operations

Changing or removing a Git remote can affect future fetch/push behavior.

GPush therefore asks for confirmation for operations such as:

```text
gp remote set-url MyProject origin <url>
```

and:

```text
gp remote remove MyProject upstream
```

Review the remote before confirming.

List configured remotes:

```text
gp remote list MyProject
```

---

# Pull and synchronization safety

Commands such as:

```text
gp repo pull MyProject
gp repo sync MyProject
```

perform repository-state checks before changing history.

GPush does not automatically resolve conflicts if synchronization fails.

---

# Autostash

For dirty working trees, selected synchronization operations support:

```text
--autostash
```

Example:

```text
gp --sync --autostash MyProject
```

or:

```text
gp --pull --autostash MyProject
```

Autostash temporarily stores local changes so the synchronization can proceed.

Use it only when you understand that the local changes will be reapplied afterward.

If applying the stash creates a conflict, normal manual Git conflict resolution is required.

---

# Dry run

Before running a normal commit workflow, you can preview it:

```text
gp --dry-run MyProject "Test commit"
```

Dry run shows the intended actions without performing the actual repository-changing steps.

This is useful when:

- testing GPush on a new repository,
- checking command interpretation,
- verifying which repository was selected,
- reviewing the expected commit/push workflow.

Dry run is intentionally not a universal simulation mode for every destructive or history-changing command.

---

# Local-only commits

To create a local commit without normal fetch/pull/push behavior:

```text
gp --no-push MyProject "Local checkpoint"
```

This is useful when:

- working offline,
- creating a temporary local checkpoint,
- postponing remote synchronization.

The remote remains unchanged.

---

# Releases

The release workflow is intentionally stricter than normal tag creation.

Example:

```text
gp tag release MyProject v1.0.0 "Release 1.0.0"
```

Before creating the release tag, GPush checks repository state.

---

## Release checks

The workflow verifies conditions including:

- the working tree is clean,
- the repository has a remote,
- the current branch has an upstream,
- local and remote history are synchronized,
- the release tag does not already exist locally,
- the release tag does not already exist remotely.

Only after the checks pass does GPush create and push the release tag.

---

# Release confirmation

Before the final release operation, GPush asks for confirmation.

This provides one last chance to verify:

- repository,
- branch,
- tag name,
- release message.

---

# Failed release push

If GPush creates the local release tag but pushing that new tag fails, the release workflow cleans up the local tag created by that failed release attempt.

This avoids leaving a local tag that appears to represent a successful release when the remote release was never published.

---

# Remote tags are not automatically deleted

Deleting a local tag:

```text
gp tag delete MyProject v1.0.0
```

does not silently remove the corresponding remote tag.

Remote release history should be changed explicitly and intentionally.

---

# Multi-repository operations

Commands such as:

```text
gp all status
gp all fetch
gp all sync
```

operate across multiple repositories.

Bulk modification is intentionally conservative.

---

# Repositories that can be skipped

During bulk synchronization, repositories can be skipped when they are:

- dirty,
- detached,
- missing a remote,
- missing required upstream information,
- diverged,
- in an unsafe Git operation,
- otherwise unsafe to modify automatically.

The exact reason is reported rather than silently forcing the repository into another state.

---

# No forced bulk synchronization

`gp all sync` is not intended to make every repository match its remote at any cost.

It does not automatically:

- discard local commits,
- reset hard to remote,
- force push,
- resolve conflicts,
- rewrite diverged history.

Repositories requiring a human decision are left for manual handling.

---

# Detached HEAD

A detached `HEAD` can be valid for inspection, but it is unsafe for many automated modification workflows.

Bulk synchronization can skip detached repositories rather than guessing which branch should be updated.

Inspect with:

```text
git status
```

Then switch to the intended branch:

```text
git switch <branch>
```

or use:

```text
gp branch switch MyProject <branch>
```

when appropriate.

---

# Diverged history

A diverged repository has local and remote commits that are not simple fast-forward updates of each other.

Inspect:

```text
git status
```

and:

```text
git log --graph --oneline --decorate --all
```

Decide manually whether the repository should be:

- rebased,
- merged,
- reset,
- otherwise reconciled.

GPush does not choose automatically.

---

# Repository with no remote

Some local repositories intentionally have no remote.

Commands that only inspect local state can still be useful, but remote synchronization cannot proceed.

Inspect:

```text
gp remote list MyProject
```

Add a remote when appropriate:

```text
gp remote add MyProject origin <url>
```

---

# Repository with no upstream

A local branch may exist without tracking a remote branch.

Inspect:

```text
git status
```

or:

```text
gp repo status MyProject
```

GPush can create/set upstream information during supported push workflows, but commands that require an existing synchronized upstream may stop until the relationship exists.

---

# Clone safety

Cloning is delegated to Git.

Example:

```text
gp clone <url>
```

GPush does not bypass Git authentication or certificate validation.

Always verify the remote URL before cloning.

---

# Self-update safety

GPush self-update uses a release-based workflow:

```text
gp update check
gp update
gp update rollback
```

Before replacing the installed launcher, GPush creates a rollback backup.

When a matching SHA-256 release asset is available, the downloaded package can be verified against it.

The downloaded package is also checked for the expected GPush launcher/version structure before installation.

---

# Update rollback

If an update causes a problem:

```text
gp update rollback
```

restores the newest local updater backup.

User configuration is stored separately from the launcher and is not replaced by a normal self-update.

---

# Configuration safety

GPush configuration is separate from repositories.

Changing:

```text
config.json
```

or the Linux GPush configuration files does not directly modify repository history.

However, configuration can affect:

- repository discovery,
- preferred remotes,
- protected branches,
- warning thresholds,
- aliases,
- favorites.

After changing repository discovery settings:

```text
gp cache refresh
```

---

# Repository cache safety

The repository cache contains discovery metadata.

Rebuilding it:

```text
gp cache refresh
```

does not modify the Git history of discovered repositories.

Likewise:

```text
gp cache add <path>
```

adds the repository to GPush's cache; it does not create Git commits or change the remote.

---

# Alias safety

Aliases are only alternate repository names.

Example:

```text
gp alias set manager RSUManager
```

Before running a repository-changing command with a new alias, verify it:

```text
gp repo status manager
```

This is useful when several repositories have similar names.

---

# Favorites safety

Favorites only affect repository navigation.

Example:

```text
gp favorite add RSUManager
```

Adding or removing a favorite does not modify the Git repository.

---

# Quick picker safety

Running:

```text
gp
```

shows recent and favorite repositories.

Selecting an entry only selects the repository for the normal GPush workflow.

The same preflight checks still apply afterward.

---

# Renormalization safety

On Windows, GPush provides:

```text
gp --renormalize MyProject
```

This stages line-ending normalization according to `.gitattributes`.

After running it, review:

```text
git status
```

and:

```text
git diff --cached
```

before committing.

Renormalization can affect many files at once, so it should always be reviewed.

---

# Sensitive data already committed

If a credential, private key or secret has already been committed, simply deleting the file in a new commit may not remove it from Git history.

GPush's risky-file checks are preventive.

For already-published secrets:

1. rotate/revoke the credential,
2. inspect repository history,
3. use an appropriate Git history-cleaning workflow if required.

GPush does not automatically rewrite repository history to remove secrets.

---

# What GPush intentionally does not automate

GPush does not automatically decide:

- how merge conflicts should be resolved,
- which side of a conflict is correct,
- whether diverged history should be merged or rebased,
- whether published commits should be rewritten,
- whether an unmerged branch should be force-deleted,
- whether a remote release tag should be removed,
- whether a detected secret is actually safe to publish.

Those decisions remain with the user.

---

# Recommended workflow when GPush stops

If GPush stops because the repository is unsafe:

```text
git status
```

is usually the best first command.

Then inspect the specific condition.

Useful commands include:

```text
git diff --name-only --diff-filter=U
git branch -vv
git remote -v
git log --graph --oneline --decorate --all
```

After resolving the Git state, rerun the original GPush command.

---

# Quick safety checklist

Before an important push or release:

```text
gp repo status MyProject
```

Verify:

- correct repository,
- correct branch,
- expected remote,
- expected upstream,
- clean or intentionally dirty working tree,
- no active merge/rebase operation,
- no unresolved conflicts.

For a release:

```text
gp repo sync MyProject
gp tag release MyProject v1.0.0 "Release 1.0.0"
```

---

# Related Wiki pages

See:

- **Commands** for command behavior
- **Configuration** for protected branches and warning thresholds
- **Examples** for practical workflows
- **Installation** for updater and rollback setup
