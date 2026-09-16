GPush 4.4.0 supports **Windows PowerShell 5.1+** and **Linux Bash**.

## Windows

### Requirements

- Windows
- PowerShell 5.1+
- Git in `PATH`

Check:

```powershell
$PSVersionTable.PSVersion
git --version
```

### Install

Extract the Windows release and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer places GPush in:

```text
%LOCALAPPDATA%\GPush\bin\gp.ps1
```

and adds the global `gp` command to your PowerShell profile.

Reload the profile or open a new PowerShell window:

```powershell
. $PROFILE
```

Test:

```powershell
gp version
gp config doctor
gp cache refresh
```

### PowerShell completion

Windows completion uses **memory mode by default**. It activates automatically after the first `gp` command in each PowerShell session.

No extra command is required.

Available modes:

```powershell
gp completion mode
gp completion mode memory
gp completion mode write
gp completion mode auto
gp completion mode off
```

| Mode | Behavior |
|---|---|
| `memory` | Default. Current session only, no completion persistence writes. |
| `write` | Adds a persistent completion bootstrap to the PowerShell profile. |
| `auto` | Tries persistent mode and falls back to memory if writes are blocked. |
| `off` | Disables GPush completion and restores normal PowerShell Tab behavior. |

Status:

```powershell
gp completion status
```

`memory` is useful on managed/corporate systems where profile or script writes may be restricted.

### Script blocked by Windows

If PowerShell blocks a trusted downloaded script:

```powershell
Unblock-File "$env:LOCALAPPDATA\GPush\bin\gp.ps1"
```

Only unblock files you trust.

---

## Linux

### Requirements

- Bash
- Git in `PATH`

Check:

```bash
bash --version
git --version
```

### Install

Extract the Linux package:

```bash
tar -xzf GPush-v4.4.0-linux.tar.gz
```

Then:

```bash
chmod +x install.sh
./install.sh
```

GPush is installed to:

```text
~/.local/bin/gp
```

The installer also:

- creates the Linux config when needed,
- adds `~/.local/bin` to `PATH` when possible,
- installs Bash completion,
- refreshes the repository cache.

Reload the shell if requested, then test:

```bash
gp version
gp config doctor
gp completion status
```

### Bash completion

Normally installed automatically by `install.sh`.

Manual commands:

```bash
gp completion install
gp completion status
gp completion uninstall
```

---

## After installation

Recommended first commands on both platforms:

```text
gp version
gp config doctor
gp cache refresh
gp
```

If GPush cannot find your repositories, see [[Configuration]].
