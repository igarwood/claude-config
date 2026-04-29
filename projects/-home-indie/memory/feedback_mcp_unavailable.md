---
name: MCP tools unavailable — tell user, don't workaround
description: When MCP tools are not available as native tools, tell the user rather than attempting workarounds like direct HTTP queries
type: feedback
---

When MCP tools are not loaded in the current session, tell the user the tools are not available. Do NOT attempt workarounds such as querying servers directly via curl/HTTP.

**Why:** User explicitly does not want this behavior — workarounds are surprising and circumvent expected tool availability.

**How to apply:** If a user asks to use an MCP tool (kb, analyze, dropbox, server-mcp) and it's not in the available tool list, say so clearly and stop.
