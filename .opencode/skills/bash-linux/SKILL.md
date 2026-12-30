---
name: bash-linux
description: "Read-only Bash/Linux patterns adapted to AGENTS.md. Use for portable shell scripting, command fallbacks, and text processing on Linux."
source: "Adapted from sickn33/agentic-awesome-skills (bash-linux/SKILL.md) to comply with AGENTS.md."
license: MIT
---

# Bash Linux Patterns (Read-Only)

> Adapted for `ai-mini-linux`: strictly read-only, portable across modern and legacy Linux distributions, and aligned with `AGENTS.md`. If anything here contradicts `AGENTS.md`, `AGENTS.md` always wins.

---

## 1. Operator Syntax

| Operator | Meaning | Example |
|----------|---------|---------|
| `;` | Run sequentially | `cmd1; cmd2` |
| `&&` | Run if previous succeeded | `[ -r /etc/os-release ] && grep "^PRETTY_NAME=" /etc/os-release` |
| `\|\|` | Run if previous failed | `command -v ip >/dev/null 2>&1 \|\| printf 'ip missing\n'` |
| `\|` | Pipe output | `ps aux \| awk '{print $1}'` |

---

## 2. Read-Only File & System Inspection

| Task | Command |
|------|---------|
| List directory | `ls -la` |
| Find files | `find / -xdev -perm -4000 -type f 2>/dev/null` |
| Read file | `cat /etc/issue` |
| First N lines | `head -n 20 file` |
| Search in file | `grep "^PRETTY_NAME=" /etc/os-release` |
| Disk usage | `df -h /` |
| Memory usage (portable) | `free -m` |

---

## 3. Text Processing

| Tool | Purpose | Example |
|------|---------|---------|
| `grep` | Pattern search | `grep -v -e "^#" -e "^$" /etc/crontab` |
| `sed` | Stream edit (read-only stdout) | `sed 's/^ *//'` |
| `awk` | Extract columns | `awk '$1 == "root" {print $11}'` |
| `cut` | Cut fields | `cut -d: -f1,3,7` |
| `sort` | Unique sort | `sort -u` |
| `wc` | Line count | `wc -l` |

---

## 4. Portable Command Fallbacks

Always check command availability with `command -v` and provide fallbacks for older systems:

```bash
has_cmd() {
    command -v "$1" >/dev/null 2>&1
}

if has_cmd ip; then
    ip addr | grep "inet"
elif has_cmd ifconfig; then
    ifconfig | grep "inet"
else
    printf 'Neither ip nor ifconfig is available\n'
fi
```

---

## 5. Script Template (Compliant with AGENTS.md)

- Use `#!/usr/bin/env bash`.
- Do **not** use `set -e` or `set -euo pipefail` in recon scripts: a failed check must not abort remaining checks.
- Use `printf` instead of `echo -e`, and emit ANSI colors only when stdout is a terminal (`[ -t 1 ]`).
- Never call `clear`, `kill`, `rm -f`, or network transfer commands (`curl`, `wget`).

```bash
#!/usr/bin/env bash

if [ -t 1 ]; then
    GREEN='\033[0;32m'
    YELLOW='\033[0;33m'
    RESET='\033[0m'
else
    GREEN=''
    YELLOW=''
    RESET=''
fi

log_section() { printf '\n%b[+] %s%b\n' "$GREEN" "$1" "$RESET"; }
log_info()    { printf '\n%b[*] %s%b\n' "$YELLOW" "$1" "$RESET"; }
```

---

## 6. Common Patterns

### Default variable value

```bash
value="${1:-default}"
```

### Read input line by line safely

```bash
while IFS= read -r line; do
    printf '%s\n' "$line"
done
```

### Static analysis

Always validate scripts before committing:

```bash
bash -n script.sh
shellcheck script.sh
```
