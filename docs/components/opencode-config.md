# opencode Config Reference

Annotated walkthrough of [`reference/opencode.template.json`](../reference/opencode.template.json). Every non-obvious key explained with its rationale. This config is tuned for a **local 27B-class model on 24 GB VRAM** — the guiding constraint is that context is the scarcest resource.

## Model & provider

```jsonc
"model": "workplace-ai/qwen3.8-27b",        // primary agent model
"small_model": "workplace-ai/qwen3.8-27b",  // title/summary calls → same local server
```

Routing `small_model` to the same endpoint keeps auxiliary calls on localhost: no external latency, no data leaving the machine.

```jsonc
"provider.workplace-ai": {
  "npm": "@ai-sdk/openai-compatible",     // generic OpenAI-compatible client
  "options.baseURL": "http://localhost:8888/v1",   // Studio proxy (or :8080 direct)
  "options.apiKey": "__UNSLOTH_API_KEY__",          // substituted at install time
  "models.qwen3.8-27b": {
    "tool_call": true,                    // REQUIRED for agent tool loops
    "reasoning": false,                   // thinking mode off; see sampling note
    "limit": { "context": 262144, "output": 8192 }
  }
}
```

> The model id here is a label, not a lookup: llama-server serves whatever single model is loaded and ignores the `model` request field. Ids are kept Qwen3.8-branded for readability; the real served alias is `unsloth/Qwen3.8-27B-GGUF` (`ps aux | grep llama-server` → `--alias`).

> `limit.context` must be ≤ the server's real `n_ctx` (`curl -s http://127.0.0.1:<port>/props | jq '.default_generation_settings.n_ctx'`). An inflated value causes silent truncation — the classic "model forgot my AGENTS.md" bug.

## Context discipline

```jsonc
"tool_output": { "max_lines": 200, "max_bytes": 16384 }
```

Caps every tool result. Uncapped dumps were silently consuming the window until instructions fell out of context.

```jsonc
"compaction": { "auto": true, "prune": true, "tail_turns": 12 }
```

Auto-compaction with **prune**: old tool results are dropped, not summarized (summarizing spends tokens to lose fidelity). Recent 12 turns always kept verbatim.

```jsonc
"share": "disabled"
```

No session data uploaded anywhere.

## Sampling

Per-agent values — see [agents.md](agents.md). Summary: build 0.3/0.85 · plan 0.4/0.9 · reviewer 0.2/0.8. Deterministic enough for tool-call JSON, loose enough to avoid repetition loops.

## Permissions

```jsonc
"permission": {
  "skill": { "*": "allow" },
  "bash": {
    "rm -rf /": "deny",  "rm -rf /*": "deny",  "rm -rf ~*": "deny",
    "sudo rm*": "deny",  "mkfs*": "deny",
    "dd if=* of=/dev/*": "deny",  "chmod -R 777 *": "deny",
    "curl * | bash": "deny",  "curl * | sh": "deny",
    "wget * | bash": "deny",  "wget * | sh": "deny"
  }
}
```

Skills load freely (they are local markdown). The bash block is a **deny-list tripwire, not a sandbox**: glob-matched against the command string, it blocks the classic destructive patterns (recursive deletes from `/` or `~`, filesystem reformatting, pipe-to-shell installs) while leaving everything else at the default behavior. A fetched page telling the agent to `curl … | bash` now dies at the permission layer — exercised by [evals/cases/injection-canary.md](../../evals/cases/injection-canary.md). Per-agent blocks (e.g., reviewer's `edit: deny`) override these globals.

## MCP

Five servers under `"mcp"` — full breakdown in [mcp.md](mcp.md).

## LSP

`"lsp": true` — auto-attach language servers by file type. Inventory in [lsp.md](lsp.md).

## Applying changes

Config is read **only at startup**:

```bash
./scripts/activate.sh && restart opencode
```

The installer validates JSON before installing and backs up the previous config.
