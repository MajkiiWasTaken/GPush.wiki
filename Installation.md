# Installation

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

Test the installation:

```powershell
gp --version
gp --help
```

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
