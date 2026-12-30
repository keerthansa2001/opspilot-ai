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
Docker setup and application work beyond the minimal API are pending.

## 2026-12-30 — Phase 1: first backend milestone

- Cloned the repository within the WSL home filesystem and verified the remote and branch.
- Initialized project metadata with `uv init --bare --python 3.12`, pinned Python 3.12 and synchronized the virtual environment.
- Added FastAPI and Uvicorn and implemented root and health endpoints.
- Verified the health endpoint with curl and Swagger UI; HTTP 200 observed.
- Practiced HTTP routes, decorators, dictionaries, JSON serialization and reading tracebacks.
- Ran a pytest test via FastAPI TestClient: 1 passed in 0.37 s, with one deprecation warning (before dependency migration).
- Switched the declared test dependency from httpx to httpx2; the updated dependency configuration is present in the pushed commit. A post-migration test result has not yet been supplied.
- Configured Git identity, staged project files, and pushed application commit [563f4fd](https://github.com/keerthansa2001/opspilot-ai/commit/563f4fd). The backend, test and configuration files were verified in the remote repository.

Next: rerun pytest with the final locked dependencies, configure Docker when needed, then design the synthetic incident model and data validation. No agent workflow has been implemented.
