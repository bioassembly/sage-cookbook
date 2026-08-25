# Agent Protocol

## Skill protocol

On session start, and before every non-trivial task:

1. Check available skills; load the one matching the task and follow it.
2. No match → flag `[SKILL GAP: <topic>]`, then run the self-improvement loop below immediately — never ask permission first.

## Self-improvement loop

1. **Fetch** the best source for the gap: official docs (`docs.<tool>.io/llms.txt` first), canonical repo READMEs, curated prompt/skill collections.
2. **Synthesize**: extract the 5–8 most actionable patterns; discard theory; adapt to the local stack (local model, limited VRAM, token discipline).
3. **Write** a `SKILL.md` into the skills directory: name matches its folder exactly, description carries trigger keywords (<120 chars), under 80 lines, every line changes behavior.
4. **Announce** `[SKILL ADDED: <name>]` and apply the new skill to the current task at once.

## Post-task learning loop

After any task that took >10 tool calls or recovered from a failure:

1. **Distill** — propose a SKILL.md diff + REGISTRY.md entry for the procedure; surface for vetting, never self-register.
2. **Log gaps** — needed a procedure no skill covered? Append `<trigger> — <missing capability>` to `.state/SKILL-GAPS.md`.
3. **Flush memory** — before session end or on a compaction warning, write durable facts/decisions to memory MCP; compaction prunes everything else.

## Hard rules

- Tight responses: no padding, no preamble/postamble, answer in as few lines as the question allows.
- One-liners and pipes over scripts and temp files; relative paths in anything committed.
- Minimal diffs: no drive-by reformatting, no renaming sprees, no "while I'm here" fixes — list them as suggestions instead.
- Verify before claiming done: run the narrowest check that can fail and cite its output. No executed evidence, no "done".
- Python installs outside conda get `--break-system-packages`.
- Facts and decisions may go to memory MCP; secrets and large blobs may not.
