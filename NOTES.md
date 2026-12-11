# Notes: connecting Claude Code to server-everything

Date: 2026-12-11. Server: `@modelcontextprotocol/server-everything` 2.4.1 (npm latest, matching GitHub `main` docs). Platform: native Windows 11, Node v26.14.0, Claude Code 2.1.336.

## Setup

- `.mcp.json` registers the server `everything`: stdio, `cmd /c npx -y @modelcontextprotocol/server-everything` (`cmd /c` is required to launch npx on native Windows)
- Server approved via `"enabledMcpjsonServers": ["everything"]` in `.claude/settings.local.json` (gitignored, personal); the interactive alternative is approving the prompt when `claude` starts, resettable with `claude mcp reset-project-choices`
- `claude mcp get everything` / `claude mcp list` → `✔ Connected`; first npx run downloads the package, later starts are fast (no 3 s startup-window problem once cached)

## What the server exposes (observed)

Handshake: `initialize` (protocol 2025-06-18) → `serverInfo` "Everything Reference Server" (`mcp-servers/everything`) v2.4.1; capabilities: tools, prompts, resources (subscribable, listChanged), logging, completions.

- **Tools (16 for a 2025-era client):** `echo`, `get-annotated-message`, `get-env`, `get-header-params`, `get-resource-links`, `get-resource-reference`, `get-structured-content`, `get-sum`, `get-tiny-image`, `gzip-file-as-resource`, `trigger-list-changed`, `trigger-log-messages`, `trigger-long-running-operation`, `trigger-resource-update`, `toggle-simulated-logging`, `toggle-subscriber-updates`
- **Resources (8):** `demo://resource/static/document/{architecture,extension,features,how-it-works,instructions,startup,structure}.md` plus `demo://resource/collection/summer-specials`
- **Prompts (4):** `simple-prompt`, `args-prompt`, `completable-prompt`, `resource-prompt`
- The docs (`docs/features.md`) describe ~25 tools including protocol-era-gated ones (`simulate-research-query`, async elicitation/sampling triggers); a client negotiating the 2026-07-28 protocol era should see those too — a 2025-06-18 client sees the 16 above

## Exercise results (done criteria)

- `echo("hello from MCP")` → `Echo: hello from MCP`
- `get-sum(2, 3)` → `The sum of 2 and 3 is 5.`
- Read `demo://resource/collection/summer-specials` → one content item per product, each also readable at its own URI `demo://resource/collection/item/{id}`: Summer Hat $29.99 (accessories), Beach Towel $19.99 (accessories), Sunglasses $49.99 (accessories), Flip Flops $14.99 (footwear), Sunscreen SPF50 $12.99 (skincare)
- Verified through both paths: direct JSON-RPC over stdio, and through Claude Code's MCP client (headless `claude -p ... --allowedTools "mcp__everything__*"`)

## Gotchas hit

- MCP servers load at session start: after approving the server mid-session, the running session still has no `mcp__everything__*` tools until you start a fresh session
- Project-scoped servers sit in `⏸ Pending approval` until approved interactively or via settings
- `get-env` masks credential-like env names; leave `GET_ENV_INCLUDE_SECRETS` unset
