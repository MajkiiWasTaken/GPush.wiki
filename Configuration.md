GPush keeps configuration and runtime data outside the installed launcher, so updates do not normally replace your settings.

## Common commands

```text
gp config show
gp config path
gp config doctor
```

Edit configuration without opening the file manually:

```text
gp add <key> <value>
gp remove <key> <value>
gp set <key> <value>
gp reset <key>
```

Full form:

```text
gp config add|remove|set|reset ...
```

## Supported keys

| Key | Type | Purpose |
|---|---|---|
| `search-root` | list | Directories scanned for Git repositories |
| `protected-branch` | list | Branches requiring extra safety checks |
| `ignored-directory` | list | Directory names skipped while scanning |
| `default-remote` | value | Preferred remote, usually `origin` |
| `large-file-threshold` | value | Large-file warning threshold in MB |

Examples:

```text
gp add search-root D:\Projects
gp add protected-branch develop
gp remove ignored-directory build
gp set default-remote origin
gp set large-file-threshold 50
gp reset large-file-threshold
```

After changing search roots or ignored directories:

```text
gp cache refresh
```

---

## Windows

Main data directory:

```text
%LOCALAPPDATA%\GPush\
```

Typical files:

```text
config.json
repos.json
recent.json
backups\
```

Main config:

```text
%LOCALAPPDATA%\GPush\config.json
```

Typical defaults:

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

### Windows completion mode

The completion mode is separate from repository configuration.

```powershell
gp completion mode
```

Available modes:

- `memory` — default; current session only
- `write` — persistent PowerShell profile bootstrap
- `auto` — persistent when possible, otherwise memory
- `off` — GPush completion disabled

Change it with:

```powershell
gp completion mode auto
```

---

## Linux

Main configuration:

```text
~/.config/gpush/config
```

Repository cache:

```text
~/.cache/gpush/repos
```

Other GPush files can include:

```text
~/.config/gpush/aliases
~/.config/gpush/favorites
~/.config/gpush/recent
~/.config/gpush/completion.bash
```

A typical Linux config looks like:

```text
search_root=/home/user/Projects
protected_branch=main
protected_branch=master
protected_branch=release/*
ignored_directory=node_modules
ignored_directory=bin
ignored_directory=obj
ignored_directory=.venv
ignored_directory=target
default_remote=origin
large_file_mb=25
```

Linux Bash completion is managed with:

```bash
gp completion install
gp completion status
gp completion uninstall
```

---

## Aliases

Aliases are short names for repositories:

```text
gp alias set manager RSUManager
gp repo status manager
gp alias list
gp alias remove manager
```

---

## Favorites

Favorites stay pinned in the quick repository picker:

```text
gp favorite add RSUManager
gp favorite list
gp favorite remove RSUManager
```

`gp fav ...` is an alias for `gp favorite ...`.

---

## Diagnostics

Run:

```text
gp config doctor
```

Use it when:

- Git is not detected,
- repositories are missing,
- a search root is invalid,
- cache data looks wrong,
- remote/SSH setup is not behaving as expected.

If repositories are missing:

```text
gp config show
gp cache refresh
gp cache list
```

Keep search roots reasonably narrow. Avoid scanning an entire drive unless necessary.
