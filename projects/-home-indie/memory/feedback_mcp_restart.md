---
name: Do not suggest restarting Claude Code for MCP
description: Restarting Claude Code does not fix missing analyze-mcp tools and loses context
type: feedback
---

Do NOT suggest restarting Claude Code to resolve missing MCP tools.

**Why:** Restarting (a) loses conversation context and (b) does not make analyze-mcp tools available anyway — the tools simply do not appear in the session regardless.

**How to apply:** When analyze-mcp tools are unavailable, do not recommend a restart. Work around the limitation instead. Config is now in `~/.claude/settings.local.json` (full lab setup, 4 servers). If tools are missing it means the session started before the config was picked up — nothing a restart will reliably fix.
