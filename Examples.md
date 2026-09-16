This page contains practical GPush workflows and common command combinations.

For the complete command reference, see the **Commands** Wiki page.

---

# Quick repository picker

Run GPush without arguments:

```text
gp
```

GPush shows up to five recent repositories together with your favorites.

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

Enter a number or type a repository name.

---

# Commit and push

Commit all local changes and safely push them:

```text
gp MyProject "Fix packet parser"
```

Without a commit message:

```text
gp MyProject
```

GPush asks for the message interactively.

Using an alias:

```text
gp manager "Fix communication"
```

---

# Repository status

Check one repository:

```text
gp repo status MyProject
```

From inside the repository:

```text
gp repo status
```

Classic syntax:

```text
gp --status MyProject
```

---

# Show local changes

```text
gp repo diff MyProject
```

From inside the repository:

```text
gp repo diff
```

Classic syntax:

```text
gp --diff MyProject
```

---

# Show recent history

```text
gp repo log MyProject
```

This displays the recent decorated Git history.

Classic syntax:

```text
gp --log MyProject
```

---

# Open a repository

```text
gp repo open MyProject
```

Classic syntax:

```text
gp --open MyProject
```

---

# Fetch remote changes

```text
gp repo fetch MyProject
```

Classic syntax:

```text
gp --fetch MyProject
```

---

# Pull a repository

```text
gp repo pull MyProject
```

For a dirty working tree with temporary autostash:

```text
gp --pull --autostash MyProject
```

Use autostash only when you intentionally want GPush to temporarily stash local work during synchronization.

---

# Synchronize a repository

```text
gp repo sync MyProject
```

For a dirty working tree with temporary autostash:

```text
gp --sync --autostash MyProject
```

GPush performs safety checks before synchronizing.

---

# Local-only commit

Create a commit without fetching or pushing:

```text
gp --no-push MyProject "Local checkpoint"
```

This is useful for creating a local checkpoint when you do not want to contact the remote yet.

---

# Dry run

Preview a normal commit workflow without changing Git state:

```text
gp --dry-run MyProject "Test commit"
```

Use this when you want to see what GPush would do before performing the real operation.

---

# Amend the last commit

```text
gp --amend MyProject
```

Use this only when the latest commit can safely be rewritten.

---

# Undo the last unpushed commit

```text
gp --undo MyProject
```

GPush keeps the changes staged while removing the latest unpushed commit.

---

# Work with branches

## List branches

```text
gp branch list MyProject
```

From inside the repository:

```text
gp branch list
```

Classic syntax:

```text
gp --branches MyProject
```

## Create a branch

```text
gp branch new MyProject feature/api
```

## Switch branches

```text
gp branch switch MyProject main
```

## Delete a merged branch

```text
gp branch delete MyProject feature/old
```

GPush uses safe branch deletion.

## Remove safe stale branches

```text
gp branch prune MyProject
```

Only branches that pass the pruning safety checks are removed.

---

# Protected branches

When committing directly on a protected branch, GPush can ask for confirmation.

If you intentionally want to bypass the extra confirmation:

```text
gp --allow-protected MyProject "Release fix"
```

Use this only when you know the operation belongs directly on the protected branch.

---

# Stash local work

Create a stash:

```text
gp stash push MyProject
```

List stashes:

```text
gp stash list MyProject
```

Restore the newest stash:

```text
gp stash pop MyProject
```

---

# Create a tag

Create an annotated tag:

```text
gp tag create MyProject v1.0.0
```

With a custom message:

```text
gp tag create MyProject v1.0.0 "Release 1.0.0"
```

Push the tag:

```text
gp tag push MyProject v1.0.0
```

---

# Create a release

Create and push a checked release tag:

```text
gp tag release MyProject v1.0.0 "Release 1.0.0"
```

The release workflow performs additional checks before the tag is created and pushed.

A typical release flow can be:

```text
gp repo status MyProject
gp repo sync MyProject
gp tag release MyProject v1.0.0 "Release 1.0.0"
```

---

# Delete a local tag

```text
gp tag delete MyProject v1.0.0
```

This removes the local tag only.

---

# Manage remotes

## List remotes

```text
gp remote list MyProject
```

## Add a remote

```text
gp remote add MyProject upstream <url>
```

Example:

```text
gp remote add MyProject upstream https://github.com/example/MyProject.git
```

## Change a remote URL

```text
gp remote set-url MyProject origin <url>
```

## Remove a remote

```text
gp remote remove MyProject upstream
```

---

# Repository aliases

Create an alias:

```text
gp alias set manager RSUManager
```

Then use it like a normal repository name:

```text
gp manager "Fix communication"
gp repo status manager
gp branch list manager
```

List aliases:

```text
gp alias list
```

Remove an alias:

```text
gp alias remove manager
```

---

# Favorites

Add a repository:

```text
gp favorite add MyProject
```

Short form:

```text
gp fav add MyProject
```

List favorites:

```text
gp favorite list
```

or:

```text
gp favorites
```

Remove a favorite:

```text
gp favorite remove MyProject
```

Favorites appear in:

```text
gp
```

---

# Recent repositories

Show recently used repositories:

```text
gp recent
```

The quick picker shows up to five recent repositories automatically.

---

# Repository cache

## List cached repositories

```text
gp cache list
```

## Rescan repositories

```text
gp cache refresh
```

Use this after adding, moving or deleting repositories inside configured search roots.

## Add a repository manually

```text
gp cache add .
```

or:

```text
gp cache add C:\Projects\MyProject
```

Linux example:

```text
gp cache add ~/Projects/MyProject
```

---

# Repository not found

If GPush cannot find a repository:

```text
gp cache refresh
```

Then check:

```text
gp cache list
```

If the repository is outside configured search roots:

```text
gp cache add <path>
```

---

# Clone a repository

Clone into the default destination:

```text
gp clone <url>
```

Example:

```text
gp clone https://github.com/example/project.git
```

Clone into a specific destination:

```text
gp clone <url> <destination>
```

Windows:

```text
gp clone https://github.com/example/project.git C:\Projects\project
```

Linux:

```text
gp clone https://github.com/example/project.git ~/Projects/project
```

---

# Multiple repositories

## Show status for all repositories

```text
gp all status
```

or:

```text
gp all
```

## Fetch all repositories

```text
gp all fetch
```

## Safely synchronize all repositories

```text
gp all sync
```

Unsafe repositories are skipped rather than forcefully modified.

---

# Check configuration

```text
gp config show
```

Show the configuration file location:

```text
gp config path
```

Run diagnostics:

```text
gp config doctor
```

A useful troubleshooting sequence is:

```text
gp config doctor
gp cache refresh
gp cache list
```

---

# Project information

Detect the project type:

```text
gp project info MyProject
```

From inside the current repository:

```text
gp project info
```

Possible detected types include Rust, .NET, Node.js, Python and C/C++ with CMake.

---

# Build a project

```text
gp project build MyProject
```

Examples of detected build tools:

```text
Rust       -> cargo
.NET       -> dotnet
Node.js    -> npm / pnpm / yarn
Python     -> Python project tooling
C/C++      -> CMake
```

---

# Run project tests

```text
gp project test MyProject
```

---

# Run a project

```text
gp project run MyProject
```

GPush only runs a project when a safe default can be determined for the detected project type.

---

# Open a project

```text
gp project open MyProject
```

---

# Open a shell in a project

```text
gp project shell MyProject
```

On Windows this opens PowerShell in the selected project directory.

On Linux an interactive shell is opened in the project directory.

---

# Check for a GPush update

```text
gp update check
```

---

# Install a GPush update

```text
gp update
```

or:

```text
gp update install
```

GPush creates a rollback backup before replacing the installed launcher.

---

# Roll back a GPush update

```text
gp update rollback
```

This restores the newest available GPush updater backup.

---

# Renormalize line endings

Windows GPush exposes a helper for repositories using `.gitattributes`:

```text
gp --renormalize MyProject
```

A typical workflow after changing line-ending rules is:

```text
gp --renormalize MyProject
git status
git diff --cached
```

Review the staged changes before committing.

---

# LF / CRLF warnings

Git on Windows can display messages such as:

```text
warning: in the working copy of 'windows/gp.ps1',
LF will be replaced by CRLF the next time Git touches it
```

These are line-ending warnings, not merge conflicts.

A repository can define its intended line endings with `.gitattributes`.

Example:

```gitattributes
* text=auto

*.ps1 text eol=crlf
*.bat text eol=crlf
*.cmd text eol=crlf

*.sh text eol=lf
*.md text eol=lf
```

After adding or changing `.gitattributes`, you can renormalize the repository.

---

# Risky or large files

If GPush warns about sensitive or large files, review them before committing.

When the files are intentional:

```text
gp --allow-risky-files MyProject "Add required binary"
```

Do not use this flag just to silence an unexpected warning.

---

# Active merge or rebase

GPush intentionally stops when Git reports an active merge, rebase, cherry-pick or revert.

For example, during a rebase:

```text
git status
```

Resolve the files, then:

```text
git add .
git rebase --continue
```

To cancel:

```text
git rebase --abort
```

After the Git operation is complete, run GPush again.

---

# Unresolved conflicts

Check Git status:

```text
git status
```

List unresolved files directly:

```text
git diff --name-only --diff-filter=U
```

Resolve each conflict, stage the resolved files and continue the Git operation.

Normal Git stderr warnings such as LF/CRLF conversion warnings are not unresolved conflicts.

---

# Example daily workflow

A simple daily workflow could be:

```text
gp
gp repo status MyProject
gp MyProject "Implement API changes"
```

Or using a favorite repository and alias:

```text
gp favorite add RSUManager
gp alias set manager RSUManager

gp repo status manager
gp manager "Fix vehicle update handling"
```

---

# Example feature branch workflow

Create the branch:

```text
gp branch new MyProject feature/api
```

Work normally, then commit:

```text
gp MyProject "Implement API endpoint"
```

Inspect status:

```text
gp repo status MyProject
```

Later switch back:

```text
gp branch switch MyProject main
```

Delete the merged feature branch:

```text
gp branch delete MyProject feature/api
```

---

# Example release workflow

Inspect the repository:

```text
gp repo status MyProject
```

Synchronize:

```text
gp repo sync MyProject
```

Create the release:

```text
gp tag release MyProject v2.0.0 "Release 2.0.0"
```

---

# Example multi-repository workflow

Review all repositories:

```text
gp all status
```

Refresh remote state:

```text
gp all fetch
```

Synchronize repositories that are safe to update:

```text
gp all sync
```

---

# Example setup for frequently used repositories

Add favorites:

```text
gp favorite add GPush
gp favorite add RSUManager
gp favorite add Gateway
```

Create short aliases:

```text
gp alias set rsu RSUManager
gp alias set gw Gateway
```

Then:

```text
gp
gp repo status rsu
gp gw "Fix gateway configuration"
```

---

# Classic command equivalents

Some common command-based and classic forms:

| Command syntax | Classic syntax |
|---|---|
| `gp repo status MyProject` | `gp --status MyProject` |
| `gp repo diff MyProject` | `gp --diff MyProject` |
| `gp repo log MyProject` | `gp --log MyProject` |
| `gp repo fetch MyProject` | `gp --fetch MyProject` |
| `gp repo pull MyProject` | `gp --pull MyProject` |
| `gp repo sync MyProject` | `gp --sync MyProject` |
| `gp branch list MyProject` | `gp --branches MyProject` |
| `gp tag list MyProject` | `gp --tags MyProject` |
| `gp remote list MyProject` | `gp --remotes MyProject` |
| `gp favorite list` | `gp --favorites` |
| `gp config doctor` | `gp --doctor` |

The command-based syntax is recommended for normal use.

---

# Help

For all available commands and options:

```text
gp --help
```

or:

```text
gp help
```

For detailed descriptions, see the **Commands** and **Configuration** Wiki pages.
