GPush keeps user settings outside the installed script so updates do not overwrite your configuration.

## Windows

Configuration is stored in:

```text
%LOCALAPPDATA%\GPush\config.json
```

Example:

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

Show the active configuration:

```text
gp config show
```

Show the config path:

```text
gp config path
```

## Linux

Configuration is stored in:

```text
~/.config/gpush/
```

The main configuration file is:

```text
~/.config/gpush/config
```

Aliases and favorites are stored separately in the same directory.

Repository cache is stored in:

```text
~/.cache/gpush/
```

## Search roots

Search roots define where GPush looks for Git repositories.

Windows example:

```json
"searchRoots": [
  "$HOME\\Documents\\Project",
  "$HOME\\Documents"
]
```

Linux example:

```text
search_root=~/Projects
search_root=~/Documents
```

## Protected branches

By default, GPush protects:

```text
main
master
release/*
```

Protected branches require additional confirmation before direct commit or push operations.

## Default remote

The default remote is:

```text
origin
```

If it is not available, GPush can use another configured remote.

## Large file threshold

The default warning threshold is:

```text
25 MB
```

Large files are checked before staging changes.

## Aliases

Aliases provide shorter repository names:

```text
gp alias set manager RSUManager
gp repo status manager
```

## Favorites

Repositories can be added to favorites:

```text
gp favorite add RSUManager
gp favorite list
```

## Diagnostics

Use:

```text
gp config doctor
```

to check Git, configuration, repository search roots and other basic setup.
