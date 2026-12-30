# ai-mini-linux

A portable, read-only Linux reconnaissance script (`script.sh`) maintained with an AI-assisted workflow (OpenCode, Custom Agents, and Skills) under strict Human-in-the-Loop controls.

## Usage

```bash
chmod +x script.sh
./script.sh
```

Save output to a plain-text report (ANSI colors are automatically disabled when stdout is not a terminal):

```bash
./script.sh > report.txt
```

`*.txt` files are ignored in `.gitignore` so system reports are never accidentally committed.

## Repository Layout

| Path | Purpose |
|---|---|
| `script.sh` | Single-file read-only Linux system reconnaissance script |
| `AGENTS.md` | Persistent coding, security, and workflow rules for agents |
| `VISION.md` | Long-term goal, target audience, and non-goals |
| `opencode.json` | OpenCode permission guardrails (allow / ask / deny) |
| `.opencode/agents/security-reviewer.md` | Read-only security review subagent |
| `.opencode/skills/` | Reusable skills (`commit-message`, `bash-linux`, `create-readme`) |
| `.github/pull_request_template.md` | Pull request checklist |

## Disclaimer

Run this script only on systems you own or have explicit written authorization to assess.
