# Skills

A skill is a markdown instruction module (`SKILL.md` with YAML frontmatter: `name`, `description`) that the agent loads on keyword match. Skills may bundle helper scripts alongside `SKILL.md` (e.g. `pdf-inplace-editing/pdf_edit.py`); the installer copies the whole directory. Skills keep expertise **out of the system prompt** (zero standing token cost) and **in version control** (reviewable, portable).

Canonical copies live in [`reference/skills/`](../reference/skills/). Installed globally to `~/.config/opencode/skills/` by `scripts/activate.sh`.

## The thirteen skills

| Skill | Purpose | Origin |
|---|---|---|
| `token-efficiency` | Context-budget discipline; retrieval ladder (grep → slices → LSP → context7 → full read); output hygiene | authored for this harness |
| `agentic-coding` | Working agreements: plan-then-edit, minimal diffs, verify each step, failure handling | authored for this harness |
| `verification-before-completion` | Hard gate: no "done" claims without executed evidence (beta) | adapted from obra/superpowers |
| `systematic-debugging` | 4-phase root-cause loop; max 3 fix attempts then escalate (beta) | adapted from obra/superpowers |
| `web-scraping` | Decision ladder: public API → curl/static → playwright → give up honestly; parsing patterns | authored for this harness |
| `skill-evaluation` | Benchmark skills/prompts/model changes with test cases and quantitative comparison | authored for this harness |
| `skill-acquisition` | Vetted online skill acquisition: search trusted sources, verify, register provenance, install | self-improvement loop (vetted copy) |
| `security-audit` | OWASP Top-10 audit workflow for PHP/CodeIgniter apps | acquired in-session |
| `statistical-data-visualization` | Viz correctness/bias checks for bioinformatics reports | acquired in-session |
| `tool-installation` | conda/bioconda-first installs; avoid pip-on-new-Python failures | acquired in-session |
| `pdf-inplace-editing` | Zero-layout-drift PDF editing/anonymization: content-stream byte swaps, raster re-lettering, pixel-diff verification (`pdf_edit.py`) | acquired in-session |
| `skill-maker` | Author/edit/evaluate skills to best practice: research ladder, RED-GREEN-REFACTOR test loop, provenance registration | synthesized from anthropics/skills + obra/superpowers |
| `github-repo-best-practices` | Repo + README audit/build standard: community health files, Diátaxis docs, AI/ML and bioinformatics overlays | synthesized from paperswithcode + nf-core specs |

## The provenance registry

[`reference/skills/REGISTRY.md`](../reference/skills/REGISTRY.md) is an **append-only log**: every acquired skill gets a line with date, name, source URL, and a note. Before searching the web for a new skill, check the registry — you may already have it. This makes audits possible and prevents unvetted content from entering silently.

Format:

```
- YYYY-MM-DD <skill-name> <- <source repo/url> (stars: N) <one-line note>
```

## Authoring conventions

- Frontmatter `description` doubles as the trigger: include the keywords that should activate it.
- Keep under ~80 lines; dense rules beat vague essays.
- Every line must change behavior — no filler.
- One skill = one trigger domain. Split when two domains activate at different times.

## Self-improvement loop

When no skill matches a task: acquire (web search of trusted sources) → verify → write SKILL.md → append REGISTRY.md → install via `activate.sh`. The `skill-acquisition` skill encodes this procedure so any future session can repeat it.

## Installation mechanics

`activate.sh` copies every `reference/skills/*/SKILL.md` (excluding `REGISTRY.md`) into `~/.config/opencode/skills/<name>/`. Edit skills in the staged copy, re-run the installer, restart opencode.

## Syncing new skills into this repo

This directory is a **snapshot** of a live system; new skills are acquired over time. To sync:

1. Confirm the new skill is complete (`SKILL.md` present) and registered in `REGISTRY.md`.
2. Copy its directory into `reference/skills/`.
3. Add a row to the table above with origin noted.

