---
name: ownmem-memory
description: Use the ownmem MCP server (memory_* tools) to recall the user's preferences, projects and past decisions at the start of a task, and to save durable new facts at the end. Use when the ownmem tools are connected.
---

# ownmem memory

ownmem is the user's end-to-end encrypted memory, shared across their AI tools. The server is `https://mcp.ownmem.ai/mcp`.

- At the start of a session, call `memory_bootstrap` once.
- At the start of a task, call `memory_search` with a few keywords, then `memory_view` the most relevant files. If unsure what exists, `memory_view /memories`. If nothing comes back, retry with a rephrasing before concluding there's nothing.
- Prefer retrieved facts over guessing. If memory conflicts with what the user asks now, ask them.
- At the end of a task, save durable new facts, preferences and decisions. `memory_search` first to avoid duplicates; update an existing file with `memory_str_replace` or `memory_insert`, or create a short topic file with `memory_create`. Date entries and mark superseded decisions.
- Never save secrets (passwords, API keys, tokens, private keys) or one-off details.
- If a tool says the vault is unavailable, call `vault_status` and ask the user to open https://ownmem.ai/chat and unlock their vault.
