# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Config + documentation only — there is no build, lint, or test suite. It connects Claude Code to the MCP test server `@modelcontextprotocol/server-everything` (v2.4.1) at **project scope** on native Windows and records what that server exposes. Evidence discipline: every claim in `NOTES.md` and `run-log.md` traces to captured tool output, with unverified items listed separately. `README.md` has the file-layout table; `setup-submission.zip` bundles the submission artifacts (`setup-log.txt`, `NOTES.md`, `CLAUDE.md`, `run-log.md`).

## Goal

Connect Claude Code to the server and exercise what it exposes.

## Workflow

1. `.mcp.json` registers the server `everything`: stdio, launched via `cmd /c npx -y @modelcontextprotocol/server-everything`
2. Approve the project-scope server: interactively at first `claude` start, or persistently with `"enabledMcpjsonServers": ["everything"]` in `.claude/settings.local.json` (gitignored). Reset choices: `claude mcp reset-project-choices`
3. MCP servers load at session start — after approving, start a fresh session (e.g. `claude --continue`); a session that predates the approval sees no `mcp__everything__*` tools
4. Check status with `/mcp` in-session, or `claude mcp get everything` / `claude mcp list` from the shell
5. Exercise tools (`echo`, `get-sum`) and read `demo://resource/collection/summer-specials`

## How to verify

- `claude mcp list` shows `everything ... ✔ Connected`
- Tool count is protocol-era dependent: Claude Code's client (2026-07-28 era) sees 23 tools; a 2025-06-18 client sees 16 — both observed in this repo's testing
- `echo` echoes its message back; `get-sum(2, 3)` returns `The sum of 2 and 3 is 5.`
- Reading `demo://resource/collection/summer-specials` returns one content item per product (5 items, each also at `demo://resource/collection/item/{id}`)
- Prompts (4: `simple-prompt`, `args-prompt`, `completable-prompt`, `resource-prompt`) are not enumerable by harness tools — use JSON-RPC `prompts/list` or the `/mcp` UI
- Headless check: `claude -p "<task>" --allowedTools "mcp__everything__*,ReadMcpResource"` (approval prompts never appear in `-p` mode)
- `/mcp` status in a fresh session: `MSYS_NO_PATHCONV=1 claude -p "/mcp" --output-format text` → `1 MCP server: 1 connected, 0 not connected, 0 disabled` (without `MSYS_NO_PATHCONV=1`, Git Bash rewrites `/mcp` into a Windows path)

## Gotchas (learned the hard way in this repo)

- `cmd /c` is required to launch `npx` on native Windows
- First npx run downloads the package and is slow; later starts are fast — the 3 s stdio startup window was not hit once cached
- A mid-session approval leaves the running session without the server's tools until restart (servers load at session start)
- Protocol-era gating: `toggle-simulated-logging` / `toggle-subscriber-updates` exist only for 2025-era clients; `simulate-research-query`, the async elicitation/sampling tools, `trigger-event`, `trigger-multi-step-elicitation`, `trigger-url-elicitation` and `get-roots-list` appear only on the 2026-07-28 era — don't expect one fixed tool count
- `get-env` masks credential-like env names unless the server is started with `GET_ENV_INCLUDE_SECRETS=1` — leave it unset
