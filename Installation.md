GPush supports **Windows** and **Linux**.

The installation is intentionally simple: GPush installs a small launcher, keeps user configuration outside the installed script and exposes the `gp` command globally for the current user.

---

# Windows

## Requirements

- Windows
- PowerShell 5.1 or newer
- Git available in `PATH`

Check PowerShell:

```powershell
$PSVersionTable.PSVersion
```

Check Git:

```powershell
git --version
```

If both commands work, the system is ready for GPush.

---

# Windows release package

Download the Windows release package from GitHub Releases and extract it.

A typical package contains:

```text
gp.ps1
install.ps1
README.md
```

The exact package layout can differ slightly between releases, but `install.ps1` is the installer entry point.

---

# Install on Windows

Open PowerShell in the extracted release directory and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer installs GPush for the current user.

The installed launcher is placed in:

```text
%LOCALAPPDATA%\GPush\bin\gp.ps1
```

In PowerShell notation:

```powershell
$env:LOCALAPPDATA\GPush\bin\gp.ps1
```

The installer also adds the `gp` command to the PowerShell profile.

---

# Reload the PowerShell profile

After installation:

```powershell
. $PROFILE
```

You can also close and reopen PowerShell.

Then test:

```powershell
gp --version
```

and:

```powershell
gp --help
```

---

# First run

A useful first-run sequence is:

```powershell
gp --version
gp config doctor
gp cache refresh
gp
```

This:

1. verifies the installed version,
2. checks the local environment,
3. scans configured repository locations,
4. opens the Quick repository picker.

---

# Windows configuration location

Configuration is stored separately from the installed launcher:

```text
%LOCALAPPDATA%\GPush\config.json
```

Other runtime data is stored in:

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

This separation means reinstalling or updating the launcher does not normally remove your GPush settings.

See the **Configuration** Wiki page for the full file layout.

---

# PowerShell security warning

On some Windows systems, PowerShell may display:

```text
Run only scripts that you trust.
Do you want to run ...\GPush\bin\gp.ps1?
[D] Do not run  [R] Run once  [S] Suspend  [?] Help
```

This can happen when PowerShell marks downloaded scripts as originating from the internet.

If you downloaded GPush from a source you trust, unblock the installed launcher once:

```powershell
Unblock-File -Path "$env:LOCALAPPDATA\GPush\bin\gp.ps1"
```

Then:

```powershell
gp --version
```

---

# Unblock all installed GPush PowerShell scripts

If required:

```powershell
Get-ChildItem "$env:LOCALAPPDATA\GPush" -Recurse -Filter *.ps1 | Unblock-File
```

Only do this for a GPush installation you trust.

---

# `%LOCALAPPDATA%` vs `$env:LOCALAPPDATA`

`%LOCALAPPDATA%` is `cmd.exe` syntax.

For example:

```text
%LOCALAPPDATA%\GPush
```

In PowerShell, use:

```powershell
$env:LOCALAPPDATA
```

Example:

```powershell
Get-ChildItem "$env:LOCALAPPDATA\GPush"
```

Do not use:

```powershell
Unblock-File -Path %LOCALAPPDATA%\GPush\bin\gp.ps1
```

PowerShell treats `%LOCALAPPDATA%` as literal text instead of expanding the variable.

Use:

```powershell
Unblock-File -Path "$env:LOCALAPPDATA\GPush\bin\gp.ps1"
```

---

# Check the PowerShell profile

GPush exposes the `gp` command through the PowerShell profile.

Show your profile path:

```powershell
$PROFILE
```

Check whether it exists:

```powershell
Test-Path $PROFILE
```

Open it:

```powershell
notepad $PROFILE
```

If `gp` works after restarting PowerShell, no manual profile changes are required.

---

# `gp` command not found on Windows

First reload the profile:

```powershell
. $PROFILE
```

Then:

```powershell
gp --version
```

If it still does not work, verify that the installed script exists:

```powershell
Test-Path "$env:LOCALAPPDATA\GPush\bin\gp.ps1"
```

Run it directly:

```powershell
& "$env:LOCALAPPDATA\GPush\bin\gp.ps1" --version
```

If direct execution works but `gp` does not, inspect:

```powershell
$PROFILE
```

and run:

```powershell
gp config doctor
```

after restoring the command.

---

# Windows execution policy

The installer can be launched with:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

This applies the bypass to that installer process.

It does not require permanently weakening the global PowerShell execution policy.

To inspect the current policies:

```powershell
Get-ExecutionPolicy -List
```

---

# Linux

## Requirements

- Linux
- Bash
- Git available in `PATH`

Check Bash:

```bash
bash --version
```

Check Git:

```bash
git --version
```

---

# Linux release package

Download the Linux release package from GitHub Releases.

Example:

```text
GPush-v4.2.1-linux.tar.gz
```

Use the version that matches the release you downloaded.

Do not copy an old version number from Wiki examples when installing a newer release.

---

# Extract the Linux package

Example:

```bash
tar -xzf GPush-v4.2.1-linux.tar.gz
```

Enter the extracted directory if necessary:

```bash
cd GPush-v4.2.1-linux
```

Package naming may vary slightly between releases.

---

# Install on Linux

Make the installer executable:

```bash
chmod +x install.sh
```

Run it:

```bash
./install.sh
```

GPush is installed for the current user.

The main executable is placed in:

```text
~/.local/bin/gp
```

---

# Linux PATH

The `gp` command requires:

```text
~/.local/bin
```

to be in `PATH`.

Check:

```bash
echo "$PATH"
```

Check the command:

```bash
command -v gp
```

Expected result is similar to:

```text
/home/user/.local/bin/gp
```

The installer attempts to configure the shell environment when necessary.

If your current shell session does not see the new path, open a new terminal or reload the relevant shell configuration.

Common examples:

```bash
source ~/.bashrc
```

or:

```bash
source ~/.profile
```

depending on the distribution and shell setup.

---

# Test the Linux installation

```bash
gp version
```

and:

```bash
gp help
```

The classic forms are also available where supported:

```bash
gp --version
gp --help
```

---

# First run on Linux

Recommended:

```bash
gp version
gp config doctor
gp cache refresh
gp
```

This verifies the installation, builds the repository cache and opens the Quick repository picker.

---

# Linux configuration

Default configuration directory:

```text
~/.config/gpush/
```

Main configuration:

```text
~/.config/gpush/config
```

Other persistent files can include:

```text
aliases
favorites
recent
backups/
```

Repository cache:

```text
~/.cache/gpush/
```

With XDG variables configured, GPush uses the corresponding XDG directories.

See the **Configuration** Wiki page for details.

---

# Linux executable permission

If `gp` exists but cannot be executed, check:

```bash
ls -l ~/.local/bin/gp
```

If required:

```bash
chmod +x ~/.local/bin/gp
```

Then:

```bash
gp version
```

---

# `gp: command not found` on Linux

Check whether the executable exists:

```bash
ls -l ~/.local/bin/gp
```

Check `PATH`:

```bash
echo "$PATH"
```

Check resolution:

```bash
command -v gp
```

You can test the launcher directly:

```bash
~/.local/bin/gp version
```

If this works, the problem is the shell `PATH`.

Temporarily add it:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Then:

```bash
gp version
```

To make it persistent, add the same export to the appropriate shell startup file if the installer did not already do so.

---

# Installing from the source repository

When working directly from the GPush source repository, use the platform installer included in the source tree.

## Windows

From the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File .\windows\install.ps1
```

## Linux

From the repository root:

```bash
chmod +x ./linux/install.sh
./linux/install.sh
```

This is useful when testing a development version before creating a release package.

---

# Verify the installed version

Windows:

```powershell
gp --version
```

Linux:

```bash
gp version
```

You can also use:

```text
gp version
```

with the command-based syntax supported by the current release.

Example output:

```text
GPush 4.2.1
```

Always verify the installed version after reinstalling or updating.

---

# Updating GPush

Recent GPush releases include a self-update workflow.

Check for updates:

```text
gp update check
```

Install the latest stable release:

```text
gp update
```

or:

```text
gp update install
```

GPush downloads the appropriate release package, validates it and creates a local rollback backup before replacing the installed launcher.

---

# Manual update

You can also update manually.

1. Download a newer release package.
2. Extract it.
3. Run the platform installer again.

Windows:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Linux:

```bash
chmod +x install.sh
./install.sh
```

User configuration is stored separately from the installed launcher, so a normal reinstall does not require recreating aliases, favorites or repository settings.

---

# Roll back an update

When the GPush self-updater has created a backup:

```text
gp update rollback
```

restores the newest available update backup.

Windows backups are stored below:

```text
%LOCALAPPDATA%\GPush\backups\
```

Linux backups are stored below:

```text
~/.config/gpush/backups/
```

or the corresponding XDG configuration directory.

---

# Configuration is not the installation

GPush deliberately separates the installed launcher from user data.

## Windows

Installed launcher:

```text
%LOCALAPPDATA%\GPush\bin\gp.ps1
```

User data:

```text
%LOCALAPPDATA%\GPush\
```

## Linux

Installed launcher:

```text
~/.local/bin/gp
```

User configuration:

```text
~/.config/gpush/
```

Repository cache:

```text
~/.cache/gpush/
```

This allows the launcher to be updated without replacing user settings.

---

# Reinstalling GPush

A reinstall is useful when:

- the launcher was accidentally modified,
- the PowerShell profile entry is broken,
- the Linux launcher was deleted,
- testing a newly built release package.

Run the installer again.

After reinstalling:

```text
gp version
gp config doctor
```

Your existing configuration should remain available because it lives outside the installed launcher.

---

# Uninstalling GPush

There is currently no requirement to remove configuration when removing the launcher.

If you want to preserve your settings, remove only the installed command.

## Windows

Installed GPush files are below:

```text
%LOCALAPPDATA%\GPush\
```

The launcher is:

```text
%LOCALAPPDATA%\GPush\bin\gp.ps1
```

The `gp` definition may also exist in your PowerShell profile:

```powershell
$PROFILE
```

If manually uninstalling, remove the GPush profile entry as well.

Do not delete the entire GPush data directory if you want to preserve configuration or backups.

## Linux

Installed launcher:

```text
~/.local/bin/gp
```

Remove it:

```bash
rm ~/.local/bin/gp
```

Configuration can be preserved in:

```text
~/.config/gpush/
```

Cache can be safely recreated:

```text
~/.cache/gpush/
```

---

# Complete reset

If you want to remove both GPush and all local GPush data, back up anything important first.

## Windows

Relevant data is below:

```text
%LOCALAPPDATA%\GPush\
```

This can contain:

- configuration,
- aliases,
- favorites,
- recent history,
- repository cache,
- update backups,
- installed launcher.

Also inspect the PowerShell profile:

```powershell
$PROFILE
```

## Linux

Relevant paths:

```text
~/.local/bin/gp
~/.config/gpush/
~/.cache/gpush/
```

If XDG variables are configured, the actual configuration/cache locations can differ.

---

# Verify Git configuration

GPush relies on Git for commits.

Check:

```bash
git config --global user.name
git config --global user.email
```

If these are empty, configure them:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Windows PowerShell uses the same Git commands.

The Windows `gp config doctor` command also checks global Git identity settings.

---

# SSH repositories

For repositories using SSH URLs, verify SSH separately.

Example:

```text
git@github.com:user/project.git
```

Check that SSH exists:

Windows:

```powershell
ssh -V
```

Linux:

```bash
ssh -V
```

Typical keys are stored in:

```text
~/.ssh/
```

The Windows GPush doctor can report whether common local key files are present.

GPush does not manage Git hosting credentials itself; authentication is handled by Git, SSH or the configured credential manager.

---

# HTTPS repositories

HTTPS remotes also work normally.

Example:

```text
https://github.com/user/project.git
```

Authentication is handled by Git and the system's Git credential configuration.

GPush does not store GitHub passwords or access tokens in its own configuration.

---

# Installation troubleshooting

## Git is not found

Check:

```text
git --version
```

If this fails, install Git and ensure it is available in `PATH`.

Then reopen the terminal.

---

## GPush works only with the full path

Windows example:

```powershell
& "$env:LOCALAPPDATA\GPush\bin\gp.ps1" --version
```

If that works but:

```powershell
gp --version
```

does not, reload or inspect the PowerShell profile.

Linux example:

```bash
~/.local/bin/gp version
```

If that works but:

```bash
gp version
```

does not, fix `PATH`.

---

## Repository list is empty after installation

The installation does not automatically guarantee that all repositories have already been discovered.

Run:

```text
gp cache refresh
```

Then:

```text
gp cache list
```

If necessary, configure search roots or manually add a repository:

```text
gp cache add <path>
```

---

## Configuration warning after installation

Run:

```text
gp config doctor
```

Then inspect:

```text
gp config path
```

On Windows, make sure `config.json` contains valid JSON.

On Linux, make sure the configuration uses valid `key=value` entries.

---

## Windows script is blocked

Run:

```powershell
Unblock-File -Path "$env:LOCALAPPDATA\GPush\bin\gp.ps1"
```

Then retry:

```powershell
gp --version
```

---

## Linux permission denied

Run:

```bash
chmod +x ~/.local/bin/gp
```

Then:

```bash
gp version
```

---

# Recommended post-install setup

After a fresh installation:

```text
gp config doctor
gp cache refresh
gp cache list
```

Optionally add favorite repositories:

```text
gp favorite add MyProject
```

Create aliases:

```text
gp alias set project MyProject
```

Then use the Quick picker:

```text
gp
```

At this point GPush is ready for normal use.

---

# Quick installation reference

## Windows

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
. $PROFILE
gp --version
gp config doctor
gp cache refresh
```

If blocked:

```powershell
Unblock-File -Path "$env:LOCALAPPDATA\GPush\bin\gp.ps1"
```

## Linux

```bash
tar -xzf GPush-v<VERSION>-linux.tar.gz
cd GPush-v<VERSION>-linux
chmod +x install.sh
./install.sh
gp version
gp config doctor
gp cache refresh
```

---

# Related Wiki pages

See:

- **Commands** for the full command reference
- **Configuration** for configuration files and settings
- **Examples** for common GPush workflows
