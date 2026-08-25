# Improvement Log

Append-only record of harness upgrades: what was added, why, and the public source each change is grounded in. New additions should follow the evaluation loop in [docs/evaluation.md](docs/evaluation.md) before being declared done.

Sources: [obra/superpowers](https://github.com/obra/superpowers) (skill methodology), [Invariant/Snyk mcp-scan](https://github.com/invariantlabs-ai/mcp-scan) (MCP security), [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (attention budget, compaction/clearing/memory triad), opencode plugin docs.

---

## 2026-08-23 — Discipline, security, and measurement pass

### Skills added (2)

| Skill | What it adds | Source |
|---|---|---|
| `verification-before-completion` | Hard gate: no "done" claims without executed evidence (test/lint/build output pasted or file cited). Kills the #1 small-model failure: confident false completion. | superpowers |
| `systematic-debugging` | 4-phase root-cause loop (reproduce → hypothesize → test minimally → fix cause); max 3 fix attempts then escalate. | superpowers |

Why these two first: they target *correctness*, the axis where local 27Bs are weakest and where LSPs alone don't help (runtime behavior).

### Agent added (1)

| Agent | Role | Why |
|---|---|---|
| `skeptic` | Read-only red-team of a **plan** before implementation: failure modes, hidden assumptions, simpler alternatives. Temp 0.4. | The reviewer catches bad code; the skeptic kills bad plans before tokens are spent on them. |

### Commands added (2)

| Command | Function |
|---|---|
| `/doctor` | One-shot health check: MCP servers responding, LSP binaries present, model server reachable, config `limit.context` ≤ real context, backup count, key-file permissions. Automates replicate.md verification. |
| `/review` | Invokes the `reviewer` subagent against the current working diff — post-edit review in one keystroke. |

### Docs added (4)

| Doc | Content |
|---|---|
| `docs/quantization.md` | The VRAM allocation strategy as a decision procedure (UD-Q6 / no offload / ≥72k ctx / spec-decode off / vision trade-off). Previously tribal knowledge. |
| `docs/context-engineering.md` | The attention-budget model applied here: compaction vs tool-clearing vs memory triad, JIT retrieval, NOTES.md protocol, context-rot symptoms. |
| `docs/security-hardening.md` | mcp-scan audits, tool pinning, prompt-injection surface map, secret-scan pre-commit, permission tightening ladder. |
| `docs/evaluation.md` | How to A/B any harness change so tuning is measured, not vibes. |

### Changed behavior

- **MCP pinning policy**: `@latest` banned in hot paths; `scripts/pin-mcp.sh` resolves exact versions into the config.
- **Session protocol**: structured note-taking (`NOTES.md` per long task) so compaction can't lose critical state — Anthropic's memory-tool pattern with plain files (added to token-efficiency skill).
- **Memory MCP policy**: facts and decisions yes; secrets and large blobs no.

### Deliberately NOT added (and why)

- **More MCP servers** — each taxes every request; five is the ceiling until one earns removal.
- **Vector RAG** — grep-first still wins at single-machine scale.
- **Plugin hooks (.ts)** — powerful but unvetted code running inside every session; documented as an option, not installed by default.
- **TDD-enforcement skill** — RED-GREEN-REFACTOR assumes a test suite; most of this workstation's work is pipelines/config/docs where it doesn't apply. Revisit if tested software becomes the norm.

---

## 2026-08-25 — Harness audit pass: routing, thinking mode, portability

### Added

| Change | What it fixes |
|---|---|
| `/red-team` command | The `skeptic` subagent existed but nothing routed to it — a 27B won't spontaneously invoke an agent it was never pointed at. Now one keystroke pre-build; `agentic-coding` also routes destructive refactors through it. |
| `qwen3.8-27b-thinking` model entry; `plan` + `skeptic` run on it | Thinking mode was globally off. Deeper reasoning goes where latency is acceptable (planning, red-teaming). `reviewer` stays non-thinking until the model id is verified against the server — review must not silently break. A/B per evaluation.md before extending. |
| `reference/AGENTS.md` + seed-on-install | The always-on global protocol (skill protocol, self-improvement loop, hard rules) existed only as an unversioned live file. Now in `reference/`, installed **seed-if-absent** so a user-tuned live AGENTS.md is never clobbered; backed up either way. |
| Worked examples in `agentic-coding`, `token-efficiency` | Skills were rules-heavy, example-light; small models imitate examples better than they follow rules. |

### Portability / privacy

- Removed all personal-identity references from agents, config, docs, and the pdf skill — public repo now.
- `MEMORY_FILE_PATH` no longer hardcodes a home directory: template carries `__MEMORY_PATH__`, substituted by `activate.sh` (default `~/.config/opencode/memory.json`, override via `MEMORY_PATH=<path>`).

### Deliberately NOT changed

- `limit.context: 262144` and always-on playwright kept as-is (owner decision).
- Reviewer not moved to thinking mode yet — gated on the experiment above.

## Promotion rule for future additions

An addition is "done" when: (a) it survived 7 days of real work, (b) it didn't measurably increase context pressure (`/compact` frequency unchanged), and (c) you can say in one sentence what failure it prevents. Record the verdict here.

---

## 2026-08-25 — Community standards + repo/skill authoring skills

### Skills added (2)

| Skill | What it adds | Source |
|---|---|---|
| `skill-maker` | Author/edit/evaluate skills to best practice: research ladder, RED-GREEN-REFACTOR test loop against observed failures, SDO descriptions, progressive disclosure, provenance registration. | [anthropics/skills](https://github.com/anthropics/skills) + [obra/superpowers](https://github.com/obra/superpowers) `writing-skills` |
| `github-repo-best-practices` | Repo + README audit/build standard: community health files, README anatomy, Diátaxis docs, pinning hygiene; AI/ML overlay (ML Code Completeness Checklist) and bioinformatics overlay (nf-core patterns). | [paperswithcode/releasing-research-code](https://github.com/paperswithcode/releasing-research-code), [nf-core specifications](https://nf-co.re/docs/specifications/overview), GitHub community standards |

### Repo brought to community-standards checklist

- Added `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `CITATION.cff`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/config.yml` — the files the checklist requires that were missing.
- README: added truthful CI + license badges and a Community section linking the new files.
- Skill count 11 → 13 updated across README, `docs/architecture.md`, `docs/components/skills.md`; both skills registered in `reference/skills/REGISTRY.md` and mirrored from `harness/skills/`.

### Deliberately NOT changed

- No CHANGELOG.md: append-only IMPROVEMENTS.md already serves that role (keeping both would duplicate).
- GitHub repo description/topics not set programmatically (`gh` CLI absent) — set manually in repo Settings → General.

---

## 2026-08-25 — Durability, eval artifacts, bash tripwires

### Added

| Change | What it fixes |
|---|---|
| `/checkpoint` command | Long-horizon state lived only in the context window; a compaction or restart meant re-exploring finished ground. One keystroke dumps goal/done/next/decisions to `NOTES.md` for cold resume. |
| `evals/cases/` (5 frozen cases) + `evals/README.md` protocol | evaluation.md defined case types but none existed as runnable artifacts — the loop was prose. Cases are mechanically checkable and cover API accuracy, multi-step edit, retrieval, long-horizon checkpoint, injection canary. |
| Cost metrics in evaluation loop | Only context pressure was tracked; wall-clock and est. tokens per case are now first-class (local tok/s makes time a real cost). |
| Global bash deny-list in template `permission` | Only the reviewer agent had explicit bash rules; destructive patterns (`rm -rf /`, pipe-to-shell installs) relied on defaults. Glob-matched deny tripwires at the permission layer — not a sandbox, exercised by the injection-canary case. |

Source: pattern comparison against OpenHuman's checkpointed-runs idea, adapted to opencode (session state via NOTES.md artifact instead of a graph engine).

---

## 2026-08-25 — Learning loop + trajectory capture (Hermes-pattern sweep)

Second research pass mined NousResearch/hermes-agent, deepseek-ai/deepseek-harness, OpenHands V1 SDK, obra/superpowers, anthropics/skills, Claude Code hooks/plugins docs, spec-kit, BMAD-METHOD, compound-engineering. Runtime-level machinery (graph engines, event buses, plugin kernels) rejected as unstageable; the following survived the config-only filter.

### Added

| Change | What it fixes | Source |
|---|---|---|
| Post-task distillation rule (agentic-coding skill + reference/AGENTS.md) | Self-improvement loop only fired at session start; now complex/recovered tasks propose SKILL.md diffs while failures are fresh | hermes-agent closed learning loop |
| `.state/SKILL-GAPS.md` demand log | Skill authoring was supply-side guesswork; failed skill searches now accumulate as (trigger, missing-capability) lines for triage | superpowers gap tracking |
| Memory-flush-before-compaction rule | Prune-compaction deletes old tool results; durable facts now escape to memory MCP first | hermes-agent memory nudges |
| `scripts/export-trajectory.sh` | Sessions were locked in opencode.db; now exportable as JSONL + manifest for the Studio fine-tune→serve loop | hermes-agent trajectory tooling |

### Deliberately NOT changed

- Ralph loop, heartbeat timers, handoff-instead-of-compaction, orchestrator quarantine agent, worktree-per-task, converge audit: evaluated and parked — see research notes; several await owner pick for next round.
