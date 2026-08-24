# LSP Layer

## Why this exists

A local model cannot reliably self-verify code. Language servers give the agent **compiler-grade ground truth** — types, definitions, diagnostics — inside its edit loop. For a 27B model this is the single biggest quality multiplier after context discipline: it converts "I think this API works" into "the language server confirms it resolves."

opencode attaches servers automatically when matching files open. No per-project setup.

## Inventory

Installed to `~/.local/bin` (user-owned; npm prefix moved off system paths):

| Binary | Covers | Install source |
|---|---|---|
| `pyright-langserver` | Python | npm `pyright` |
| `bash-language-server` | Shell scripts, ops tooling | npm `@bash-lsp/bash-language-server` |
| `yaml-language-server` | YAML (CI workflows, configs) | npm `yaml-language-server` |
| `vscode-json-language-server` | JSON | npm `vscode-langservers-extracted` |
| `vscode-html-language-server` | HTML | npm `vscode-langservers-extracted` |
| `vscode-css-language-server` | CSS | npm `vscode-langservers-extracted` |
| `vscode-eslint-language-server` | JS/TS linting | npm `vscode-langservers-extracted` |
| `tailwindcss-language-server` | Tailwind classes | npm `@tailwindcss/language-server` |
| `marksman` | Markdown + Quarto `.qmd` | GitHub release binary |
| TypeScript/JS server | TS/JS | auto-installed by opencode on first use |

## Installation

```bash
./scripts/install-lsps.sh
```

Idempotent; safe to re-run. Requires Stage-1 prerequisites from [replicate.md](../docs/replicate.md) (Node 22+, npm prefix at `~/.local`).

**Verify:** `ls ~/.local/bin | grep -E 'language-server|pyright|marksman'`

## How agents should use it

Part of the retrieval ladder in the `token-efficiency` skill:

1. grep for the symbol → 2. read a slice → 3. **LSP go-to-definition** instead of reading module-by-module → 4. context7 for external libs → 5. full-file read last.

LSP diagnostics also act as post-edit verification: after editing Python/TS/YAML, the agent sees type errors immediately without running anything.
