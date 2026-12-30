# Troubleshooting

| Symptom | Explanation | Resolution / status |
|---|---|---|
| Ubuntu not found in Start menu | Installation or distribution launch was not immediately apparent | Ubuntu shell was subsequently reached; verified with `cat /etc/os-release`. |
| `wsl: command not found` inside Ubuntu | `wsl` is a Windows command | Use Windows PowerShell for `wsl --list --verbose`; use `uname -r` in Ubuntu. WSL2 verified. |
| `code` not found in Windows or Ubuntu shell | Windows VS Code CLI not detected; PATH is a possible cause, not confirmed | Open Windows VS Code and use WSL: Connect to WSL through the command palette. Linux integrated terminal verified; standalone CLI remains unverified. Do not install a second VS Code via snap just to resolve this. |
| Different Python versions on Windows, Ubuntu and uv | Independent environments and managed runtimes | Select Python 3.12 for this project through uv; leave Ubuntu's system Python untouched. |

| Python parser traceback from main.py | A syntax issue was reported in the dictionary response; the exact original error text was incomplete | Corrected source and received a successful health response. Use `uv run python -m py_compile backend/main.py` for syntax checks. |
| Uvicorn `[Errno 98] Address already in use` | Existing service listening on port 8000; health endpoint was already responding | Check `ss -ltnp 'sport = :8000'` and curl before stopping a known process. Use Ctrl+C in the owning terminal; alternative port 8001 is available if unused. |
| curl /docs prints HTML | curl does not render HTML or execute Swagger UI JavaScript | Open /docs in a browser; verified GET /health returned HTTP 200 there. |
| StarletteDeprecationWarning with httpx | Installed TestClient discouraged httpx in favor of httpx2 | Migrated dev dependency to httpx2 in committed project metadata. Initial test passed before migration; post-migration result pending verification. |
| Git identity not configured inside WSL | Windows and Linux Git configurations are separate | Configured Git user.name and verified GitHub-associated email locally; application commit successfully pushed. |

When reporting new issues, document the symptom, environment, reproducible steps, actual cause (if verified), resolution and verification.
