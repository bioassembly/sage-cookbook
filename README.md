# sage-cookbook

[![ci](https://github.com/bioassembly/sage-cookbook/actions/workflows/ci.yml/badge.svg)](https://github.com/bioassembly/sage-cookbook/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Recipes for unlocking the full potential of the Qwen3.8-27B on an RTX 3090-class GPU.

> *"I saw the angel in the marble and carved until I set him free."*
> — Michelangelo

Blueprint and runbook for a **local-model AI coding workstation**: [opencode](https://opencode.ai) as the agent client, a quantized LLM served from your own GPU, and a tuned harness (MCP servers, LSPs, skills, subagents) that makes a 27B-class model behave like a disciplined coding agent.

Everything here is declarative: config files, skill definitions, and idempotent scripts. A human can read it top-to-bottom; an AI agent can extract any component and execute it.

---

## What you get

| Capability | How |
|---|---|
| Private coding agent, zero API cost | opencode → local OpenAI-compatible server → GGUF model on your GPU |
| Accurate library/API answers | `context7` MCP (version-pinned docs retrieval) |
| Compiler-grade self-verification | 9 language servers attached to the editor loop |
| Persistent memory across sessions | `memory` MCP knowledge graph |
| Structured multi-step reasoning | `sequential-thinking` MCP + `agentic-coding` skill |
| Context that never silently overflows | output caps + prune-compaction in config |
| Safe GPU operations | guardrailed scripts that refuse VRAM contention |

## Architecture

```
┌──────────────┐     OpenAI-compatible      ┌─────────────────────┐
│   opencode   │ ─────────────────────────> │ Unsloth Studio proxy │
│  (agent CLI) │   http://localhost:8888/v1 │      (:8888)         │
└──────────────┘                            └──────────┬──────────┘
       │                                               │
       │ MCP / LSP / skills                            ▼
       │ (local tooling)                    ┌─────────────────────┐
       │                                    │  llama-server        │
       ▼                                    │  (~/.unsloth)        │
  grep · LSPs · files                       └──────────┬──────────┘
       │                                               │
       ▼                                               ▼
  your repos                                    Qwen3.8-27B GGUF
  (context source)                              RTX 3090 · 24 GB
```

**Design principle:** the model is the *weakest but most expensive* component. Everything around it exists to feed it precise context and catch its mistakes cheaply — caps on noise, exact-match retrieval over embeddings, compiler diagnostics over hope.

## Repository layout

```
sage-cookbook/
├── README.md                  ← you are here
├── IMPROVEMENTS.md            ← upgrade log: what changed, why, sources
├── BACKUP.md                  ← backup & restore runbook (copy-paste commands)
├── SECURITY.md                ← secret-handling rules (read before deploying)
├── LICENSE
├── docs/
│   ├── architecture.md        ← full stack, request lifecycle, design rationale
│   ├── replicate.md           ← STEP-BY-STEP: bare machine → working harness
│   ├── operations.md          ← daily driving: serving, rollback
│   ├── troubleshooting.md     ← symptom → lever table
│   ├── quantization.md        ← VRAM allocation strategy (UD-Q6 / 72k ctx / vision trade)
│   ├── context-engineering.md ← attention budget, compaction/clearing/memory, NOTES.md
│   ├── security-hardening.md  ← mcp-scan audits, pinning, injection defenses
│   ├── evaluation.md          ← measure every harness change before keeping it
│   └── components/
│       ├── mcp.md             ← each of the 5 MCP servers: function, cost, config
│       ├── lsp.md             ← language-server layer: what/why/install
│       ├── skills.md          ← the skills + provenance registry pattern
│       ├── agents.md          ← subagents & per-agent sampling
│       └── opencode-config.md ← annotated reference of every config choice
├── evals/                      ← frozen eval cases + run protocol (feeds docs/evaluation.md)
├── reference/                 ← canonical copies of everything installed
│   ├── opencode.template.json ← sanitized config (__UNSLOTH_API_KEY__ placeholder)
│   ├── AGENTS.md              ← global agent protocol, seeded into ~/.config/opencode
│   ├── agents/                ← reviewer, bioinformatician, skeptic subagents
│   ├── commands/              ← /gpu, /checkpoint, /doctor, /review, /red-team commands
│   └── skills/                ← 13 skills + REGISTRY.md
└── scripts/
    ├── install-lsps.sh        ← idempotent language-server installer
    ├── gpu-prep.sh            ← apply RTX 3090 power limits before heavy work
    ├── pin-mcp.sh             ← resolve @latest → exact versions in config
    └── activate.sh            ← install reference/ → ~/.config/opencode (with backup)
```

## Quickstart

Full procedure: **[docs/replicate.md](docs/replicate.md)**. Short version:

```bash
# 1. Prerequisites (see replicate.md §1): NVIDIA driver, Node 22+, uv, jq, opencode
# 2. Serve a model via Unsloth Studio (see replicate.md §Stage 4)
# 3. Install language servers
./scripts/install-lsps.sh
# 4. Install harness into ~/.config/opencode (backs up existing config)
./scripts/activate.sh --key <any-non-empty-string-for-local>
# 5. Restart opencode. Config loads only at startup.
```

## Why this matters

A local model without a harness is a chatbot with delusions of agency: it hallucinates APIs, drowns its context window in tool output, and cannot verify its own edits. This setup fixes each failure class with a specific mechanism:

1. **Context overflow** → output caps (`tool_output`), prune-compaction, token-efficiency retrieval ladder.
2. **API hallucination** → context7 serves current library docs; LSPs provide real diagnostics.
3. **No memory** → memory MCP persists project facts as a knowledge graph.
4. **Destructive mistakes** → read-only reviewer subagent (`edit: deny`), pgrep guards on GPU scripts, timestamped backups with one-command rollback.

Details and evidence per component: [docs/architecture.md](docs/architecture.md).

## For AI agents reading this repo

- Each file under `docs/components/` is self-contained; extract what you need without reading the rest.
- `reference/opencode.template.json` is valid JSON except for the `__UNSLOTH_API_KEY__` placeholder — substitute any non-empty string when serving locally.
- Scripts are idempotent and safe to re-run; `activate.sh` never overwrites without backing up first.
- Never commit real API keys to this repository. See [SECURITY.md](SECURITY.md).

## Provenance

This documents a live deployment (RTX 3090 / Qwen3.8-27B GGUF / opencode 1.x). Versions current as of 2026-08; see [docs/replicate.md](docs/replicate.md) for the tested matrix.

## Community

- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md) — stage → activate → restart workflow and verification gates.
- Code of conduct: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Security: [SECURITY.md](SECURITY.md) — private disclosure; never public issues.
- Citation: [CITATION.cff](CITATION.cff).

## License

[MIT](LICENSE)
