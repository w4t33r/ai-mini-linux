# AGENTS.md

Project rules and coding standards for `ai-mini-linux`. Read this file and `VISION.md` before proposing or making any changes.

If a skill contradicts these rules, AGENTS.md always wins.

## Scope

- Keep the tool as a single Bash script: `script.sh` in the repository root.
- Write all code, documentation, issues, and pull requests in English.

## Coding Rules

- Use `#!/usr/bin/env bash` as the shebang.
- Do not enable `set -e` or `set -euo pipefail`: a single missing tool or permission-denied check must not abort the rest of the reconnaissance output.
- Prefer `printf` over `echo -e` for portable, predictable output formatting.
- Never call `clear`; only emit ANSI color codes when stdout is a terminal (`[ -t 1 ]`) so redirected output remains plain text.
- Always quote variable expansions (`"$var"`).
- Check for command availability with `command -v` and provide fallbacks for older Linux distributions (e.g., `ip` -> `ifconfig`, `ss` -> `netstat`, `/proc/cpuinfo` instead of `lscpu`).
- Keep comments minimal: only explain *why* a non-obvious decision was made, never *what* the code does. Rules belong in `AGENTS.md`, not in code comments.

## Security & Privacy Rules

- The script is strictly read-only. Never modify system files, change permissions, stop/kill processes, or install packages.
- Never use `sudo` interactively (`sudo -n -l` is acceptable only with non-interactive fallback).
- Never collect, print, or store credentials, private keys, password hashes, tokens, or personal user files.
- Prefer `id -un` over `$USER` and `uname -srm` over `uname -a` to avoid spoofable environment variables and unnecessary hostname/build noise.
- Never print, log, or commit `GH_TOKEN` or any `.env` files.

## Verification & Workflow

- Run `shellcheck script.sh` and `bash -n script.sh` before creating a pull request; zero ShellCheck warnings are allowed.
- Work one GitHub issue at a time on a dedicated feature branch. Never push directly to `main`.
- Keep changes focused on the active issue; do not refactor unrelated sections without approval.
- Commits and PRs created with OpenCode AI assistance are marked with `Assisted-by: OpenCode (<model>)` in the commit message and the `ai-assisted` label on the PR.
