GPush keeps user configuration and runtime data outside the installed script.

This means GPush can be updated or reinstalled without replacing your repository settings, aliases, favorites or recent-repository history.

Windows and Linux use the same general concepts, but their configuration formats and file layout are different.

---

# Configuration commands

The main configuration commands are:

```text
gp config show
gp config path
gp config doctor
```

The equivalent classic options are:

```text
gp --config
gp --config-path
gp --doctor
```

## Show the active configuration

```text
gp config show
```

Displays the configuration currently used by GPush.

## Show the configuration file path

```text
gp config path
```

Prints the platform-specific path to the main configuration file.

This is useful when you want to edit the configuration manually.

## Run diagnostics

```text
gp config doctor
```

Checks the local GPush environment and reports basic configuration or installation problems.

See [Diagnostics](#diagnostics) below for details.

---

# Windows

## Configuration directory

Windows stores GPush data in:

```text
%LOCALAPPDATA%\GPush\
```

In PowerShell, the same path is represented by:

```powershell
$env:LOCALAPPDATA\GPush
```

Typical files include:

```text
%LOCALAPPDATA%\GPush\
├── config.json
├── repos.json
├── recent.json
└── backups\
```

The exact set of files depends on which GPush features have been used.

## Main configuration file

```text
%LOCALAPPDATA%\GPush\config.json
```

The file is created automatically when needed.

Default configuration:

```json
{
  "searchRoots": [
    "$HOME\\Documents\\Project",
    "$HOME\\Documents"
  ],
  "ignoredDirectories": [
    "node_modules",
    "bin",
    "obj",
    ".venv",
    "venv",
    "target",
    "packages",
    ".vs",
    ".idea"
  ],
  "protectedBranches": [
    "main",
    "master",
    "release/*"
  ],
  "largeFileThresholdMB": 25,
  "defaultRemote": "origin",
  "aliases": {},
  "favorites": []
}
```

GPush loads the file at startup and fills missing values with built-in defaults.

Older configuration files therefore remain usable when newer fields such as aliases or favorites are introduced.

If the JSON file is invalid, GPush falls back to built-in defaults for the current run and reports the configuration problem.

---

# Windows configuration fields

## `searchRoots`

Defines directories that GPush scans when discovering Git repositories.

Default:

```json
"searchRoots": [
  "$HOME\\Documents\\Project",
  "$HOME\\Documents"
]
```

`$HOME` is expanded when GPush loads the configuration.

Example:

```json
"searchRoots": [
  "$HOME\\Documents\\Project",
  "$HOME\\source",
  "D:\\Projects"
]
```

After changing search roots, rebuild the repository cache:

```text
gp cache refresh
```

or:

```text
gp --refresh
```

### Recommendations

Use a small number of directories that actually contain projects.

For example:

```json
"searchRoots": [
  "$HOME\\Documents\\Project",
  "D:\\Git"
]
```

Avoid adding very broad roots such as:

```text
C:\
```

because repository discovery must recursively inspect the configured locations.

---

## `ignoredDirectories`

Defines directory names that repository discovery should skip.

Default:

```json
"ignoredDirectories": [
  "node_modules",
  "bin",
  "obj",
  ".venv",
  "venv",
  "target",
  "packages",
  ".vs",
  ".idea"
]
```

These defaults avoid scanning common build outputs, dependency directories and IDE metadata.

Example with additional directories:

```json
"ignoredDirectories": [
  "node_modules",
  "bin",
  "obj",
  ".venv",
  "venv",
  "target",
  "packages",
  ".vs",
  ".idea",
  "dist",
  "build"
]
```

Changes affect repository discovery the next time the cache is rebuilt.

```text
gp cache refresh
```

---

## `protectedBranches`

Defines branches that require additional confirmation before potentially dangerous direct operations.

Default:

```json
"protectedBranches": [
  "main",
  "master",
  "release/*"
]
```

Typical protected branches include:

- `main`
- `master`
- release branches
- deployment branches

Example:

```json
"protectedBranches": [
  "main",
  "master",
  "develop",
  "release/*",
  "production"
]
```

GPush supports protected-branch patterns used by its branch protection checks, including the default trailing-wildcard pattern:

```text
release/*
```

A protected branch is not made read-only. GPush instead adds another confirmation step before relevant operations.

When you intentionally want to bypass the confirmation in the classic workflow:

```text
gp --allow-protected MyProject "Release fix"
```

Use this only when the operation is intentional.

---

## `largeFileThresholdMB`

Controls the file-size threshold used by GPush safety checks before staging files.

Default:

```json
"largeFileThresholdMB": 25
```

This means files at or above the configured threshold can trigger an additional warning.

Example:

```json
"largeFileThresholdMB": 50
```

The value must be a positive integer.

This is a warning threshold, not a Git file-size limit.

When intentionally working with files detected by the risky-file checks, the classic workflow provides:

```text
gp --allow-risky-files MyProject "Add generated data"
```

Review the files before bypassing the warning.

---

## `defaultRemote`

Defines the preferred Git remote.

Default:

```json
"defaultRemote": "origin"
```

Example:

```json
"defaultRemote": "github"
```

GPush first tries to use the configured preferred remote.

If it is not available in a repository, GPush can fall back to another configured remote depending on the operation and repository state.

For most repositories, keeping:

```text
origin
```

is recommended.

---

## `aliases`

Aliases map short names to repositories.

Default:

```json
"aliases": {}
```

Example:

```json
"aliases": {
  "manager": "RSUManager",
  "fw": "rsu_fw",
  "gw": "Gateway"
}
```

Normally aliases should be managed through GPush instead of editing the JSON manually:

```text
gp alias set manager RSUManager
gp alias set fw rsu_fw
gp alias list
gp alias remove manager
```

Aliases can then replace repository names:

```text
gp repo status manager
gp manager "Fix communication"
```

---

## `favorites`

Stores favorite repositories used by the Quick repository picker.

Default:

```json
"favorites": []
```

Example:

```json
"favorites": [
  "RSUManager",
  "Gateway",
  "GPush"
]
```

The recommended way to manage them is:

```text
gp favorite add RSUManager
gp favorite remove RSUManager
gp favorite list
```

Short form:

```text
gp fav add RSUManager
gp fav remove RSUManager
gp fav list
```

Favorites can also be listed with:

```text
gp favorites
```

Favorites are shown in the Quick repository picker:

```text
gp
```

They are kept separate from the Recent section so the same repository is not displayed twice.

---

# Windows runtime files

## Repository cache

Windows repository cache:

```text
%LOCALAPPDATA%\GPush\repos.json
```

The cache stores discovered repositories so GPush does not need to recursively scan search roots for every command.

Rebuild it with:

```text
gp cache refresh
```

List cached repositories:

```text
gp cache list
```

Add a repository manually:

```text
gp cache add C:\Projects\MyProject
```

The cache can safely be rebuilt from the configured search roots.

---

## Recent repositories

Recent repository history is stored in:

```text
%LOCALAPPDATA%\GPush\recent.json
```

GPush records recently used repositories automatically.

Show them with:

```text
gp recent
```

The Quick repository picker:

```text
gp
```

uses this history and displays up to five recent repositories.

Favorites are excluded from the Recent section of the picker to avoid duplicate entries.

---

## Update backups

Self-update rollback backups are stored below:

```text
%LOCALAPPDATA%\GPush\backups\
```

The updater creates a backup before replacing the installed `gp.ps1`.

The newest backup can be restored with:

```text
gp update rollback
```

These backups are separate from repository data.

---

# Linux

Linux follows the XDG directory layout.

By default:

```text
~/.config/gpush/
~/.cache/gpush/
```

If the XDG environment variables are configured, GPush uses:

```text
$XDG_CONFIG_HOME/gpush/
$XDG_CACHE_HOME/gpush/
```

instead.

---

# Linux file layout

Default configuration directory:

```text
~/.config/gpush/
```

Files used by GPush include:

```text
~/.config/gpush/
├── config
├── aliases
├── favorites
├── recent
└── backups/
```

Repository cache:

```text
~/.cache/gpush/repos
```

Unlike the Windows implementation, Linux does not store all user settings in one JSON file.

---

# Linux main configuration file

Default path:

```text
~/.config/gpush/config
```

The file uses a simple:

```text
key=value
```

format.

Repeated `search_root` entries are supported.

Example:

```text
search_root=~/Projects
search_root=~/Documents
default_remote=origin
large_file_mb=25
```

Lines beginning with `#` can be used as comments.

Example:

```text
# Work repositories
search_root=~/Projects

# Personal repositories
search_root=~/Documents

default_remote=origin
large_file_mb=25
```

---

# Linux configuration fields

The current Linux configuration parser reads these settings:

```text
search_root
default_remote
large_file_mb
```

Other Linux defaults such as protected branch patterns and ignored directory names are currently built into the script.

---

## `search_root`

Adds a repository discovery root.

Example:

```text
search_root=~/Projects
search_root=~/Documents
search_root=/srv/git
```

A leading `~` is expanded to the current user's home directory.

If no valid `search_root` entries are loaded, GPush uses the built-in defaults:

```text
~/Projects
~/Documents
```

After changing search roots:

```text
gp cache refresh
```

---

## `default_remote`

Defines the preferred Git remote.

Default:

```text
default_remote=origin
```

Example:

```text
default_remote=github
```

Empty values are ignored.

---

## `large_file_mb`

Defines the large-file warning threshold.

Default:

```text
large_file_mb=25
```

Example:

```text
large_file_mb=50
```

Only positive numeric values are used.

Invalid values are ignored and the existing/default value remains active.

---

# Linux built-in defaults

The Linux implementation currently contains these defaults directly in the script.

## Protected branches

```text
main
master
release/*
```

These are not currently loaded from the Linux `config` file.

## Ignored directories

The Linux implementation currently ignores common directories including:

```text
node_modules
bin
obj
.venv
venv
target
packages
.idea
.vscode
.vs
```

These are also currently built into the Linux script rather than loaded from `~/.config/gpush/config`.

This is an important difference from the Windows JSON configuration.

---

# Linux aliases

Linux stores aliases separately:

```text
~/.config/gpush/aliases
```

Manage them through GPush:

```text
gp alias set manager RSUManager
gp alias list
gp alias remove manager
```

The file is maintained automatically and normally does not need to be edited manually.

---

# Linux favorites

Favorites are stored in:

```text
~/.config/gpush/favorites
```

Manage them with:

```text
gp favorite add RSUManager
gp favorite list
gp favorite remove RSUManager
```

or:

```text
gp fav add RSUManager
gp fav list
gp fav remove RSUManager
```

Favorites are used by the Quick repository picker:

```text
gp
```

---

# Linux recent repositories

Recent repository history is stored in:

```text
~/.config/gpush/recent
```

Show it with:

```text
gp recent
```

Recent entries are maintained automatically as repositories are used.

The Quick picker displays up to five recent repositories, excluding repositories already shown as favorites.

---

# Linux repository cache

The repository cache is stored in:

```text
~/.cache/gpush/repos
```

or, when `XDG_CACHE_HOME` is configured:

```text
$XDG_CACHE_HOME/gpush/repos
```

Commands:

```text
gp cache list
gp cache refresh
gp cache add <path>
```

---

# Linux update backups

Updater backups are stored in:

```text
~/.config/gpush/backups/
```

or below the configured `XDG_CONFIG_HOME`.

Restore the newest updater backup with:

```text
gp update rollback
```

---

# Search roots

Search roots are one of the most important GPush settings.

They tell GPush where repository discovery is allowed to search.

## Windows

```json
"searchRoots": [
  "$HOME\\Documents\\Project",
  "$HOME\\Documents"
]
```

## Linux

```text
search_root=~/Projects
search_root=~/Documents
```

After modifying them:

```text
gp cache refresh
```

Without rebuilding the cache, previously cached repositories may remain visible and newly added roots may not yet be represented.

---

# Repository discovery and cache

GPush separates repository discovery from normal command execution.

The basic flow is:

```text
Search roots
    ↓
Repository scan
    ↓
Repository cache
    ↓
Normal GPush commands
```

This avoids recursively searching the filesystem every time GPush is started.

Rebuild discovery data:

```text
gp cache refresh
```

Show the result:

```text
gp cache list
```

If a repository exists outside the configured roots, add it manually:

```text
gp cache add <path>
```

---

# Protected branches

GPush uses protected branches as a safety mechanism.

Default patterns:

```text
main
master
release/*
```

Protected branches can trigger additional confirmation before direct commit or synchronization actions.

They do not modify Git branch protection settings on GitHub, GitLab or another hosting platform.

GPush protection is entirely local to the GPush workflow.

## Windows

Protected branch patterns can be configured in `config.json`:

```json
"protectedBranches": [
  "main",
  "master",
  "release/*",
  "production"
]
```

## Linux

The current Linux implementation uses built-in protected branch patterns:

```text
main
master
release/*
```

They are not currently parsed from the Linux `config` file.

---

# Default remote behavior

The preferred remote is:

```text
origin
```

on both platforms.

GPush uses the configured preferred remote when possible.

If that remote is not available, some workflows can select another configured remote.

The actual repository state always matters; changing the GPush default does not create or rename Git remotes.

View repository remotes with:

```text
gp remote list MyProject
```

---

# Large-file safety

Default threshold:

```text
25 MB
```

GPush can warn before staging unusually large files.

This is intended to catch mistakes such as:

- binary build artifacts,
- archives,
- firmware images,
- database files,
- generated data,
- accidentally copied large files.

It does not replace `.gitignore` or Git LFS.

Configure it on Windows:

```json
"largeFileThresholdMB": 50
```

Configure it on Linux:

```text
large_file_mb=50
```

---

# Aliases and configuration

Aliases are persisted between GPush sessions.

Example:

```text
gp alias set manager RSUManager
```

Then:

```text
gp repo status manager
gp branch list manager
gp manager "Fix API"
```

Windows stores aliases inside:

```text
config.json
```

Linux stores aliases in:

```text
~/.config/gpush/aliases
```

Use GPush commands to manage aliases instead of editing their storage manually.

---

# Favorites and configuration

Favorites are also persistent.

Add:

```text
gp favorite add RSUManager
```

List:

```text
gp favorite list
```

Remove:

```text
gp favorite remove RSUManager
```

Windows stores favorites inside `config.json`.

Linux stores them in:

```text
~/.config/gpush/favorites
```

Favorites directly affect the Quick picker:

```text
gp
```

---

# Editing the configuration manually

Manual editing is supported, but stop any currently running GPush command before changing its files.

First locate the main configuration:

```text
gp config path
```

Then edit it with your preferred editor.

After changing repository discovery settings, rebuild the cache:

```text
gp cache refresh
```

## Windows example

```powershell
notepad (gp config path)
```

Or open the file directly:

```powershell
notepad "$env:LOCALAPPDATA\GPush\config.json"
```

Make sure the file remains valid JSON.

## Linux example

```bash
nano "$(gp config path)"
```

or:

```bash
nano ~/.config/gpush/config
```

Keep one configuration entry per line.

---

# Backing up configuration

Because GPush configuration is stored outside the installed script, copying the GPush data directory is enough to preserve most user-specific settings.

## Windows

Back up:

```text
%LOCALAPPDATA%\GPush\
```

Important user data includes:

```text
config.json
recent.json
```

The repository cache can always be rebuilt.

## Linux

Back up:

```text
~/.config/gpush/
```

This preserves:

```text
config
aliases
favorites
recent
backups/
```

The cache below:

```text
~/.cache/gpush/
```

does not normally need to be backed up because it can be rebuilt.

---

# Resetting configuration

If you want to start with a clean configuration, back up the existing GPush data first.

## Windows

The main file is:

```text
%LOCALAPPDATA%\GPush\config.json
```

If it is missing, GPush can recreate a default configuration.

After resetting discovery settings:

```text
gp cache refresh
```

## Linux

The main file is:

```text
~/.config/gpush/config
```

If no configuration file exists, Linux uses its built-in defaults.

Aliases, favorites and recent history are separate files, so deleting only `config` does not remove them.

---

# Diagnostics

Run:

```text
gp config doctor
```

when repository discovery, Git setup or GPush configuration does not behave as expected.

---

## Windows doctor

The Windows implementation performs a more detailed diagnostic pass.

It checks areas including:

### Configuration

Whether the GPush configuration is valid and usable.

Example:

```text
[OK] Config
```

or a warning when the JSON configuration is invalid.

### Search roots

Checks whether configured search roots exist.

Example:

```text
[OK] Search roots
```

A missing subset can produce a warning.

If none exist, the diagnostic fails.

### Git

Checks whether `git` is available in `PATH`.

It also inspects global:

```text
user.name
user.email
```

when Git is available.

### Data directory

Checks whether the GPush data directory exists or can be created.

### Repository cache

Checks whether `repos.json` exists and contains valid JSON.

If the cache is missing or invalid:

```text
gp cache refresh
```

can rebuild it.

### SSH

Checks whether the `ssh` command is available.

It also looks for common private-key filenames in:

```text
~/.ssh/
```

such as:

```text
id_ed25519
id_rsa
id_ecdsa
id_dsa
```

This is only a basic local check. It does not prove that authentication to a specific Git server will succeed.

### Current repository remote

When `gp config doctor` is run from inside a Git repository, GPush can also report the selected current remote and its URL.

---

## Linux doctor

The current Linux diagnostic is intentionally simpler.

It checks:

- whether Git is available,
- whether the GPush configuration directory exists,
- whether at least one configured search root exists.

Run:

```text
gp config doctor
```

Example:

```text
Doctor

  [OK] Git
  [OK] Config directory
  [OK] Search roots: 2
```

---

# Common configuration problems

## Repository cannot be found

First refresh the cache:

```text
gp cache refresh
```

Then:

```text
gp cache list
```

If the repository is outside configured search roots:

```text
gp cache add <path>
```

or add its parent directory to the search roots.

---

## Search root no longer exists

Run:

```text
gp config show
```

Check the listed roots and edit the configuration if necessary.

Then rebuild:

```text
gp cache refresh
```

---

## Wrong remote is selected

Inspect the repository:

```text
gp remote list MyProject
```

Then check:

```text
gp config show
```

The preferred remote is controlled by:

Windows:

```json
"defaultRemote": "origin"
```

Linux:

```text
default_remote=origin
```

---

## Configuration file is invalid on Windows

Check:

```text
gp config doctor
```

Windows requires valid JSON.

Common mistakes include:

- missing commas,
- trailing invalid characters,
- unmatched braces,
- incorrect quoting.

GPush falls back to built-in defaults for the run when the file cannot be parsed.

---

## Favorites disappeared from the picker

Check:

```text
gp favorite list
```

Then add the repository again if necessary:

```text
gp favorite add MyProject
```

Also make sure the repository still exists and can be resolved by GPush.

---

## Recently used repository is missing

Recent history is updated automatically.

The Quick picker intentionally shows only up to five recent repositories.

For the full recent list:

```text
gp recent
```

Repositories already present in Favorites are intentionally omitted from the Recent part of the Quick picker.

---

# Platform comparison

| Setting / data | Windows | Linux |
|---|---|---|
| Main config | `%LOCALAPPDATA%\GPush\config.json` | `~/.config/gpush/config` |
| Config format | JSON | `key=value` |
| Search roots | Configurable | Configurable |
| Default remote | Configurable | Configurable |
| Large-file threshold | Configurable | Configurable |
| Ignored directories | Configurable in JSON | Built into script |
| Protected branches | Configurable in JSON | Built into script |
| Aliases | Inside `config.json` | Separate `aliases` file |
| Favorites | Inside `config.json` | Separate `favorites` file |
| Recent history | `recent.json` | `recent` |
| Repository cache | `repos.json` in GPush data dir | `~/.cache/gpush/repos` |
| Update backups | `%LOCALAPPDATA%\GPush\backups\` | `~/.config/gpush/backups/` |
| XDG support | No | Yes |

---

# Recommended configuration

For most users, the defaults require little or no modification.

A practical setup is:

## Windows

```json
{
  "searchRoots": [
    "$HOME\\Documents\\Project"
  ],
  "ignoredDirectories": [
    "node_modules",
    "bin",
    "obj",
    ".venv",
    "venv",
    "target",
    "packages",
    ".vs",
    ".idea"
  ],
  "protectedBranches": [
    "main",
    "master",
    "release/*"
  ],
  "largeFileThresholdMB": 25,
  "defaultRemote": "origin",
  "aliases": {},
  "favorites": []
}
```

## Linux

```text
search_root=~/Projects
search_root=~/Documents
default_remote=origin
large_file_mb=25
```

Then build the repository cache:

```text
gp cache refresh
```

and verify the setup:

```text
gp config doctor
```

---

# Related commands

```text
gp config show
gp config path
gp config doctor

gp cache list
gp cache refresh
gp cache add <path>

gp alias list
gp alias set <alias> <project>
gp alias remove <alias>

gp favorite list
gp favorite add <project>
gp favorite remove <project>

gp recent
```

For the full CLI reference, see the **Commands** Wiki page.
