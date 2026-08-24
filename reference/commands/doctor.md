---
description: One-shot health check of the whole harness — MCP servers, LSPs, model server, context-limit match, backups, key permissions. Read-only.
agent: build
---

Run this harness health check and report a table of PASS/FAIL rows. Read-only: never restart or kill anything.

1. **Model server**: `curl -s --max-time 5 http://127.0.0.1:8888/v1/models | jq -r '.data[0].id'` — must return the model id.
2. **Context match**: compare `limit.context` in `~/.config/opencode/opencode.json` against the server's real context (Studio dashboard or `/props`). FAIL if config > real.
3. **MCP servers**: for each of context7/sequential-thinking/playwright/fetch/memory — is its process up (`pgrep -af 'mcp|uvx'`) and does a trivial call respond? Note any that errored at session start.
4. **LSP binaries**: `ls ~/.local/bin | grep -cE 'language-server|pyright|marksman'` — expect ≥ 10 entries.
5. **Key file permissions**: `stat -c '%a' ~/.config/opencode/opencode.json` — expect 600.
6. **Backup hygiene**: count `~/.config/opencode/backup-*` dirs; flag if > 3 (prune suggestion).
7. **MCP audit freshness**: when did `uvx mcp-scan@latest` last run? If never/unknown → suggest running it now.

Then report:
- One line per check: PASS/FAIL + the observed value.
- A final line: overall verdict and the single most important fix if anything failed.

CRITICAL: report only. Do not fix, prune, or restart anything yourself unless asked.
