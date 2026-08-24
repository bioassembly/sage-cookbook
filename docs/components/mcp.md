# MCP Servers

Five servers, deliberately capped. Every server adds its tool schemas to **every** request — that is a permanent token tax. Rule: *add nothing without removing something.*

| Server | Type | Function | Token cost | Keep because |
|---|---|---|---|---|
| `context7` | remote | Current library/API docs on demand | Low (on-demand) | Kills API hallucination from stale training data |
| `sequential-thinking` | local (npx) | Structured reasoning scratchpad | Low | Helps <32B models plan multi-step edits |
| `fetch` | local (uvx) | Any URL → clean markdown, no browser | Low | Cheapest web access; default for static pages |
| `playwright` | local (npx) | Real Chromium via accessibility tree | **High** | Only for JS-rendered pages / UI testing |
| `memory` | local (npx) | Persistent knowledge graph across sessions | Low | Project facts survive restarts |

Config lives in [`reference/opencode.template.json`](../reference/opencode.template.json) under `"mcp"`.

---

## context7

- **Type:** remote (`https://mcp.context7.com/mcp`, timeout 20 s)
- **Use when:** touching any library API — even "well known" ones. Training data goes stale; this doesn't.
- **Tools:** `resolve-library-id` → `query-docs`. Resolve first, then query.
- **Failure mode:** none local; needs internet.

## sequential-thinking

- **Type:** local, `npx -y @modelcontextprotocol/server-sequential-thinking`
- **Use when:** multi-step planning, debugging hypotheses, revising decisions mid-chain.
- **Why it helps small models:** externalizes the reasoning loop into structured steps instead of one long error-prone generation.
- **Honest note:** benefit is anecdotal, not benchmarked. Cheap enough to keep; A/B it with the `skill-evaluation` skill if in doubt.

## fetch

- **Type:** local, `uvx mcp-server-fetch`
- **Use when:** reading any URL — docs pages, raw GitHub files, API responses.
- **Prefer over playwright whenever** content is static: no browser launch, tiny token footprint.

## playwright

- **Type:** local, `npx -y @playwright/mcp@latest`, env `PLAYWRIGHT_NO_SANDBOX=1`
- **Use when:** JS-rendered SPAs, scraping behind client-side rendering, browser-based testing.
- **Cost warning:** snapshots/screenshots cost thousands of tokens. Decision ladder in the `web-scraping` skill: public API → curl/static HTML → playwright last.
- **Known risk:** `@latest` is unpinned — pin the version for reproducibility.

## memory

- **Type:** local, `npx -y @modelcontextprotocol/server-memory`
- **Storage:** `MEMORY_FILE_PATH` points at a JSON knowledge graph (entities + observations + relations). The installer defaults it to `~/.config/opencode/memory.json`; override with `MEMORY_PATH=<path> ./scripts/activate.sh` to keep it beside a versioned harness instead.
- **Use when:** facts that must survive restarts — project layout, decisions, credentials locations (names only, never values), user preferences.

---

## Adding or removing a server

1. Edit `"mcp"` in the staged config.
2. Re-run `scripts/activate.sh`, restart opencode.
3. Before adding: can grep/context7/fetch do the job? If yes, don't add.
4. After adding: watch context usage for a session. If `/compact` fires noticeably more, the new server costs more than it pays.
