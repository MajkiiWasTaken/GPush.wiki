GPush is a cross-platform Git helper for **Windows PowerShell** and **Linux Bash**.
It focuses on fast repository navigation, safe Git workflows, project commands and multi-repository maintenance.

**Current release: 4.4.0**

## Start here

- [[Installation]] — install GPush on Windows or Linux
- [[Commands]] — command reference
- [[Configuration]] — search roots, aliases, favorites and completion
- [[Examples]] — common workflows
- [[Safety]] — what GPush will and will not automate

## Quick start

```text
gp
gp MyProject "Fix packet parser"
gp repo status MyProject
gp project info MyProject
gp help
```

Running `gp` without arguments opens the repository picker using recent and favorite repositories.

## Main features

- repository discovery and cache
- commit / pull / sync / push workflows
- branches, tags, remotes and stash
- aliases and favorites
- project detection, build, test and run
- multi-repository status/fetch/sync
- self-update and rollback
- Tab completion on Windows and Linux
- safety checks for conflicts, protected branches and risky files

## Platforms

| Platform | Shell | Completion |
|---|---|---|
| Windows | PowerShell 5.1+ | Memory mode by default; optional persistent modes |
| Linux | Bash | Installed by the Linux installer |

For the fastest setup, continue with [[Installation]].
