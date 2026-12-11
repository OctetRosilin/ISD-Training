# Run an MCP server

## Goal

Connect Claude Code to the MCP test server `@modelcontextprotocol/server-everything` at project scope and exercise what it exposes.

## Workflow

1. `.mcp.json` registers the server `everything`: stdio, launched via `cmd /c npx -y @modelcontextprotocol/server-everything`
2. On the first interactive session in this folder, approve the project-scope server when prompted (reset choices: `claude mcp reset-project-choices`)
3. Check status with `/mcp` in-session, or `claude mcp get everything` / `claude mcp list` from the shell
4. Exercise tools (`echo`, `get-sum`) and read `demo://resource/collection/summer-specials`

## How to verify

- `claude mcp list` shows `everything ... ✓ Connected`
- `/mcp` lists the server's tools, resources, and prompts
- `echo` echoes its message back; `get-sum(2, 3)` returns 5
- Reading `demo://resource/collection/summer-specials` returns one content item per collection entry

## Gotchas

- `cmd /c` is required to launch `npx` on native Windows
- npx cold start can exceed Claude Code's 3 s stdio startup window; if the server fails to start, `npm i -g @modelcontextprotocol/server-everything` and point the command at the installed copy instead
- Project-scope servers need interactive approval; approval state lives in `~/.claude.json`
- `get-env` masks credential-like env names unless the server is started with `GET_ENV_INCLUDE_SECRETS=1` — leave it unset
- Some tools are protocol-era gated (server 2.4.1 serves both 2025-era and 2026-07-28-era MCP clients from one process)
