---
name: MCP server connection preference
description: The analyze MCP server should connect at session start, but not be used unless prompted
type: feedback
---

The `analyze` MCP server (localhost:8080) should be connected at the start of every session (so its tools are available), but do NOT use any of its skills unless the user explicitly asks. Connecting is fine; invoking skills proactively is not.
