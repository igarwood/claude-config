---
name: MCP server configuration — correct location
description: Claude Code reads MCP servers from ~/.claude.json, not settings.json or settings.local.json
type: feedback
---

Claude Code does NOT load MCP servers from `~/.claude/settings.json` or `~/.claude/settings.local.json`. The correct config location is `~/.claude.json`.

**Why:** Discovered 2026-03-12 when servers were correctly configured in settings files but never appeared as tools. `claude mcp list` confirmed zero custom servers loaded. The CLI `claude mcp add` writes to `~/.claude.json`.

**How to apply:**
- Always use `claude mcp add --transport http --scope user <name> <url>` to register HTTP MCP servers
- `--scope user` puts them in the user-level section of `~/.claude.json` (available in all projects)
- Use `claude mcp list` to verify servers are connected before assuming they're available
- Do not edit `settings.json` / `settings.local.json` for MCP server registration
