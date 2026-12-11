# Notes: what the everything server exposed in this session

Date: 2026-12-11. Platform: native Windows 11, Node v26.14.0, npm 11.21.3, git 2.56.1, Claude Code 2.1.336. Server package: `@modelcontextprotocol/server-everything` 2.4.1 (npm `latest`; GitHub `main` package.json reports the same version). Every claim below comes from tool output captured in this session; nothing is filled in from documentation alone.

## Setup performed

- `.mcp.json` (committed): server `everything`, stdio, `cmd /c npx -y @modelcontextprotocol/server-everything`
- Approved via `"enabledMcpjsonServers": ["everything"]` in `.claude/settings.local.json` (gitignored); `claude mcp list` went from `⏸ Pending approval` to `✔ Connected`
- First npx launch downloaded the package (slower); later launches were fast — the 3 s stdio startup window was never hit

## Observations (with source channel per claim)

### Handshake — direct JSON-RPC over stdio, client `protocolVersion: 2025-06-18`
- `serverInfo`: name `mcp-servers/everything`, title "Everything Reference Server", version 2.4.1
- capabilities: tools (listChanged), prompts (listChanged), resources (subscribe + listChanged), logging, completions

### `tools/list` — 2025-06-18-era client → 16 tools
`echo`, `get-annotated-message`, `get-env`, `get-header-params`, `get-resource-links`, `get-resource-reference`, `get-structured-content`, `get-sum`, `get-tiny-image`, `gzip-file-as-resource`, `trigger-list-changed`, `trigger-log-messages`, `trigger-long-running-operation`, `trigger-resource-update`, `toggle-simulated-logging`, `toggle-subscriber-updates`

### `tools/list` — fresh Claude Code client (headless `claude -p`) → 23 tools
The 2025-era set minus `toggle-simulated-logging` and `toggle-subscriber-updates`, plus `get-roots-list`, `simulate-research-query`, `trigger-elicitation-request`, `trigger-elicitation-request-async`, `trigger-event`, `trigger-multi-step-elicitation`, `trigger-sampling-request`, `trigger-sampling-request-async`, `trigger-url-elicitation`. This client negotiated the 2026-07-28 protocol era. Reconciliation with the docs' 25-tool list (fetched this session): 23 modern-era tools + the 2 2025-era-only toggles = 25 — the observed sets match that split exactly.

### `resources/list` → 8 resources
`demo://resource/static/document/{architecture,extension,features,how-it-works,instructions,startup,structure}.md` plus `demo://resource/collection/summer-specials`

### `prompts/list` (JSON-RPC) → 4 prompts
`simple-prompt`, `args-prompt`, `completable-prompt`, `resource-prompt`. The Claude Code harness exposes no prompt-listing MCP tool — the headless client could not enumerate them, so prompts are observable via JSON-RPC or the `/mcp` UI only.

### Tool calls — verbatim outputs
- `echo("hello from MCP")` → `Echo: hello from MCP`
- `echo("check-by-eye-123")` → `Echo: check-by-eye-123`
- `get-sum(2, 3)` → `The sum of 2 and 3 is 5.`
- `get-sum(40, 2)` → `The sum of 40 and 2 is 42.`

### `resources/read` `demo://resource/collection/summer-specials` → 5 contents (verbatim JSON captured)
One read returns one content item per product, each also addressable at its own URI `demo://resource/collection/item/{id}`:
1. Summer Hat — $29.99 — accessories
2. Beach Towel — $19.99 — accessories
3. Sunglasses — $49.99 — accessories
4. Flip Flops — $14.99 — footwear
5. Sunscreen SPF50 — $12.99 — skincare

### Channels used
- Direct JSON-RPC over stdio (piped `initialize`/`notifications/initialized`/`tools/list`/`resources/list`/`prompts/list`/`tools/call`/`resources/read` into the npx-launched server)
- Claude Code's MCP client, headless: `claude -p "<task>" --allowedTools "mcp__everything__*,ReadMcpResource"`
- `claude mcp list` / `claude mcp get everything` (health + config view)
- This interactive session never saw the server: it started before approval, and servers load at session start (confirmed via tool search — no `mcp__everything__*` tools existed here)
- The `/mcp` command in a fresh session (print mode): `1 MCP server: 1 connected, 0 not connected, 0 disabled. Use /mcp in the terminal for details.` — captured with `MSYS_NO_PATHCONV=1 claude -p "/mcp" --output-format text`

## Not verified / not observable in this session
- The full `/mcp` TUI panel (server page listing tools/resources) renders only in an interactive terminal — only the print-mode status line was captured
- Startup time was not measured — "fast after cache" is qualitative observation
- Everything else in this file traces to captured tool output

## Repository & submission
- Remote: https://github.com/OctetRosilin/ISD-Training (origin), branch `master`, pushed 2026-12-11
- Submission bundle: `setup-submission.zip` — `setup-log.txt`, `NOTES.md`, `CLAUDE.md`, `run-log.md`
- `setup-log.txt` is the exported conversation transcript up to its export time; re-export with `/export` to refresh it
