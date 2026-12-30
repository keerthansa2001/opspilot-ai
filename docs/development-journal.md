# Development journal

## 2026-12-30 — Phase 1: environment foundation

- Chose a Windows-host / WSL2 development workflow to resemble the planned Linux runtime.
- Installed Ubuntu and verified its distribution and WSL2 kernel.
- Installed Linux tooling and verified Git, curl and system Python.
- Installed uv and Python 3.12 side-by-side with Ubuntu's system Python.
- Configured VS Code with Microsoft's WSL extension and verified Git, uv and Python 3.12 from the integrated Ubuntu terminal.
- Created the public GitHub repository with an initial README, Python .gitignore and MIT license.

### Concepts practiced
- Windows and Linux tools are separate installations; the Windows drive is mounted within WSL.
- `apt update` refreshes package metadata; `apt upgrade` downloads and installs upgrades.
- The Linux home directory is preferred for development inside WSL.
- uv manages Python versions independently of the system interpreter.
- VS Code's WSL extension provides a Linux-side toolchain while retaining the Windows editor.

### Issues resolved
See [troubleshooting](troubleshooting.md). The VS Code remote connection works even though the standalone `code` CLI was not confirmed in the original shell.

### Next
Clone the repository, initialize project metadata and create the first tested API endpoint. Docker setup and all application implementation are still pending.
