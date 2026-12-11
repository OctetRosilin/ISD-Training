# Run an MCP server — ISD Training, Level 2 / Assignment 2

Connects Claude Code to the MCP test server [`@modelcontextprotocol/server-everything`](https://github.com/modelcontextprotocol/servers/tree/main/src/everything) (v2.4.1) at **project scope**, on native Windows, and exercises what it exposes. All observations in the docs come from captured tool output in the session — nothing filled in from documentation.

## Layout

| File | Purpose |
|---|---|
| `.mcp.json` | Project-scoped MCP config: server `everything`, stdio, `cmd /c npx -y @modelcontextprotocol/server-everything` |
| `CLAUDE.md` | Goal, workflow, verification steps, and gotchas for Claude sessions in this repo |
| `NOTES.md` | What the server exposed, claim by claim, with the source channel per claim |
| `run-log.md` | Run log: commands, raw outputs (JSON-RPC, headless client, `/mcp`), observed vs expected |
| `setup-log.txt` | Exported session transcript (snapshot at export time; refresh with `/export`) |
| `setup-submission.zip` | Submission bundle of the four files above |

## Quick start

1. Open this folder in Claude Code and approve the project-scope server when prompted (or set `"enabledMcpjsonServers": ["everything"]` in `.claude/settings.local.json`)
2. `claude mcp list` → `everything ... ✔ Connected`
3. In a fresh session: `/mcp` for the server page; try `echo`, `get-sum(2, 3)`; read `demo://resource/collection/summer-specials`

## Results (observed 2026-12-11)

- Tool count is protocol-era dependent: **23 tools** for Claude Code's 2026-07-28-era client, **16** for a 2025-06-18 client (the two counts reconcile exactly with the docs' 25-tool list)
- **8 resources** (7 static `demo://` docs + the `summer-specials` collection, one read returns one content per item) and **4 prompts**
- Verified via three channels: direct JSON-RPC over stdio, Claude Code's MCP client (headless `claude -p`), and the `/mcp` command

## Platform gotchas (Windows)

- `cmd /c` is required to launch `npx` from an MCP stdio config on native Windows
- Git Bash rewrites `/mcp` into a Windows path — prefix with `MSYS_NO_PATHCONV=1` when passing it to `claude -p`
- MCP servers load at session start: approving mid-session leaves the running session without the tools until restart
- First npx run downloads the package; later starts are fast (the 3 s stdio startup window was never hit once cached)
