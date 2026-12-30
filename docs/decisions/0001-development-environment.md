# ADR 0001: Linux-first development with uv

Date: 2026-12-30
Status: accepted for local development

## Context
The developer works on Windows; the target application is expected to use Linux containers and AWS. Windows and WSL already have different Python versions.

## Decision
Use Ubuntu on WSL2 for project files and execution, VS Code on Windows with its WSL extension, Git inside Ubuntu, and Python 3.12 managed by uv. Retain the OS-managed Python rather than replacing it. Commit the project dependency lockfile when generated.

## Alternatives and trade-offs
- Native Windows: fewer setup steps, but potential OS differences when deploying Linux containers.
- WSL2: closer local/runtime parity and Linux tooling; adds integration and filesystem considerations.
- System Python: already installed, but project and system dependency lifecycles differ.
- uv-managed Python 3.12: conservative starting version for ecosystem compatibility and reproducibility; dependency compatibility must still be tested.

## Consequences
Use the Linux home filesystem and explicitly select project Python. Docker and dependency setup remain pending.
