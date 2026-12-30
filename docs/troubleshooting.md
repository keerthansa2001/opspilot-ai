# Troubleshooting

| Symptom | Explanation | Resolution / status |
|---|---|---|
| Ubuntu not found in Start menu | Installation or distribution launch was not immediately apparent | Ubuntu shell was subsequently reached; verified with `cat /etc/os-release`. |
| `wsl: command not found` inside Ubuntu | `wsl` is a Windows command | Use Windows PowerShell for `wsl --list --verbose`; use `uname -r` in Ubuntu. WSL2 verified. |
| `code` not found in Windows or Ubuntu shell | Windows VS Code CLI not detected; PATH is a possible cause, not confirmed | Open Windows VS Code and use WSL: Connect to WSL through the command palette. Linux integrated terminal verified; standalone CLI remains unverified. Do not install a second VS Code via snap just to resolve this. |
| Different Python versions on Windows, Ubuntu and uv | Independent environments and managed runtimes | Select Python 3.12 for this project through uv; leave Ubuntu's system Python untouched. |

When reporting new issues, document the symptom, environment, reproducible steps, actual cause (if verified), resolution and verification.
