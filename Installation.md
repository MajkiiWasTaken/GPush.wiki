GPush supports Windows and Linux.

## Windows

### Requirements

- Windows
- PowerShell 5.1+
- Git available in `PATH`

### Install

Download the Windows release package and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer installs GPush and adds the `gp` command to your PowerShell profile.

Configuration is stored in:

```text
%LOCALAPPDATA%\GPush\config.json
```

After installation, reload your PowerShell profile:

```powershell
. $PROFILE
```

### PowerShell security warning

On some Windows systems, PowerShell may display a security warning when the `gp` command is started:

```text
Run only scripts that you trust.
Do you want to run ...\GPush\bin\gp.ps1?
[D] Do not run  [R] Run once  [S] Suspend  [?] Help
```

If you installed GPush from a source you trust, unblock the installed launcher once:

```powershell
Unblock-File -Path "$env:LOCALAPPDATA\GPush\bin\gp.ps1"
```

Then test the installation:

```powershell
gp --version
gp --help
```

To unblock all PowerShell scripts inside the GPush installation directory:

```powershell
Get-ChildItem "$env:LOCALAPPDATA\GPush" -Recurse -Filter *.ps1 | Unblock-File
```

> **Note:** `%LOCALAPPDATA%` is `cmd.exe` syntax.  
> In PowerShell commands, use `$env:LOCALAPPDATA` instead.

For example:

```powershell
$env:LOCALAPPDATA
```

Do not use this form in PowerShell:

```powershell
Unblock-File -Path %LOCALAPPDATA%\GPush\bin\gp.ps1
```

because PowerShell treats `%LOCALAPPDATA%` as a literal part of the path instead of expanding the environment variable.

## Linux

### Requirements

- Bash
- Git available in `PATH`

### Install

Extract the Linux release package:

```bash
tar -xzf GPush-v4.0.1-linux.tar.gz
```

Then run:

```bash
chmod +x install.sh
./install.sh
```

GPush is installed to:

```text
~/.local/bin/gp
```

Configuration is stored in:

```text
~/.config/gpush/
```

Repository cache is stored in:

```text
~/.cache/gpush/
```

If `~/.local/bin` is not already in `PATH`, the installer adds it to your shell configuration.

Test the installation:

```bash
gp version
gp help
```

## Update

To update GPush, download the newer release package and run the installer again.

Your configuration, aliases, favorites and repository cache are kept separately from the installed executable.
