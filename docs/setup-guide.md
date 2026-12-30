# Development environment

## Verified on 2026-12-30
| Component | Observed version / status |
|---|---|
| Ubuntu under WSL2 | 26.04.1 LTS |
| WSL2 kernel | 6.18.58.1-microsoft-standard-WSL2 |
| Git (Linux) | 2.53.0 |
| curl (Linux) | 8.18.0 |
| System Python (Linux) | 3.14.4 |
| uv | 0.14.0 |
| Project Python | 3.12.16, managed by uv |
| VS Code | WSL extension and Linux integrated terminal verified |
| Docker Desktop | Pending |

## Windows and Linux setup
1. In administrator PowerShell, run `wsl --install`, restart if prompted and initialize Ubuntu with a Linux user.
2. Verify using `wsl --list --verbose` in Windows PowerShell, or `cat /etc/os-release` and `uname -r` inside Linux.
3. In Ubuntu, run:

```bash
sudo apt update
sudo apt upgrade
sudo apt install git curl build-essential ca-certificates unzip
```

4. Install uv from the official Astral installer (inspect the script before execution if desired), then reopen the shell:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version
uv python install 3.12
uv python list --only-installed
```

5. Install VS Code on Windows and the Microsoft WSL extension. Use the command palette (Ctrl+Shift+P), choose WSL: Connect to WSL, then open a directory in the Linux home filesystem.
6. In the WSL terminal:

```bash
mkdir -p ~/projects
cd ~/projects
pwd
git --version
uv --version
python3.12 --version
```

The developer verified the Linux directory and all three executable versions in the integrated terminal. Keep the system Python untouched; select Python 3.12 explicitly for the project. Project dependencies, virtual environment and Docker are pending.

## Next steps
Clone the repository, initialize the project package, pin Python, and verify with a minimal backend.

## Official references
- [WSL installation](https://learn.microsoft.com/windows/wsl/install)
- [uv installation](https://docs.astral.sh/uv/getting-started/installation/)
- [uv Python management](https://docs.astral.sh/uv/guides/install-python/)
- [VS Code WSL development](https://code.visualstudio.com/docs/remote/wsl)
