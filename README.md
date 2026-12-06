# ownmem memory (remote MCP server)

[ownmem](https://ownmem.ai/?ref=gh-mcp) keeps one end-to-end encrypted memory that every AI can use. This repository holds the public listing for its hosted MCP server, `ai.ownmem/memory`: the registry manifest, client configuration examples and a Claude Code skill.

**The server source code is not in this repository.** The server is a hosted service; this repo only documents how to connect to it.

| | |
|---|---|
| Endpoint | `https://mcp.ownmem.ai/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 with dynamic client registration and PKCE. No API key. |
| Registry name | `ai.ownmem/memory` ([official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.ownmem)) |
| Cost | Tool calls are free; they don't use ownmem credits |
| Docs | https://ownmem.ai/docs/agents-mcp |

## Tools

| Tool | What it does |
|---|---|
| `memory_bootstrap()` | Session-start bundle: your rules, resident summary and a file index (capped at 12,000 characters) |
| `memory_search(query, limit)` | Search your memory (limit up to 20) |
| `memory_view(path, view_range?)` | Read a file or list a folder |
| `memory_create(path, file_text)` | Create a file (never overwrites) |
| `memory_str_replace(path, old_str, new_str)` | Replace text in a file |
| `memory_insert(path, insert_line, insert_text)` | Insert text at a line |
| `vault_status()` | Whether the vault is reachable, and where this connection may write |

There is no delete or rename over MCP. Each connection writes only to its own folder, `/memories/devices/<identity>/`, and can read the whole vault. Writes that contain card numbers, common API keys, private keys or password fields are refused.

## How it stays zero-knowledge

By default tool calls are relayed to your open, unlocked ownmem tab at [ownmem.ai/chat](https://ownmem.ai/chat?ref=gh-mcp), and the tab runs them against your locally decrypted vault. The server never holds your vault key. If no tab is open, the agent gets a message asking you to open and unlock it. (Agent share is an opt-in mode where you give the server a readable copy of chosen folders for read-only access without a tab; it is off unless you turn it on, and it is not zero-knowledge.) See [SECURITY.md](SECURITY.md).

## Connect a client

| Client | Setup |
|---|---|
| Claude Code | `claude mcp add --transport http --scope user ownmem https://mcp.ownmem.ai/mcp`, then `/mcp` → ownmem → Authenticate |
| Claude.ai / Claude Desktop | Settings → Connectors → Add custom connector → `https://mcp.ownmem.ai/mcp` |
| ChatGPT | Settings → Apps & Connectors → Advanced → Developer mode → Create → URL `https://mcp.ownmem.ai/mcp`, authentication OAuth |
| Codex CLI | `codex mcp add ownmem --url https://mcp.ownmem.ai/mcp`, then `codex mcp login ownmem` |
| Cursor | [`clients/cursor.mcp.json`](clients/cursor.mcp.json) → `~/.cursor/mcp.json` |
| Cline | [`clients/cline.mcp.json`](clients/cline.mcp.json) (Streamable HTTP), or the `mcp-remote` config below. Agent-readable steps: [`llms-install.md`](llms-install.md) |
| Windsurf | [`clients/windsurf.mcp.json`](clients/windsurf.mcp.json) → `~/.codeium/windsurf/mcp_config.json` |
| VS Code | `code --add-mcp '{"name":"ownmem","type":"http","url":"https://mcp.ownmem.ai/mcp"}'` or [`clients/vscode.mcp.json`](clients/vscode.mcp.json) |
| stdio-only clients | [`clients/stdio-mcp-remote.json`](clients/stdio-mcp-remote.json) (via `mcp-remote`) |
| MCP Inspector | `npx @modelcontextprotocol/inspector` → Streamable HTTP → the endpoint |

On first use your browser opens the consent page at `ownmem.ai/chat/connect`; check which app is asking and click **Allow**. Per-client guides: [Claude Code](https://ownmem.ai/docs/integrations/claude-code) · [Codex](https://ownmem.ai/docs/integrations/codex) · [Cursor](https://ownmem.ai/docs/integrations/cursor) · [ChatGPT](https://ownmem.ai/docs/integrations/chatgpt).

## Try it on Glama

The server is listed on Glama: [glama.ai/mcp/connectors/ai.ownmem/memory](https://glama.ai/mcp/connectors/ai.ownmem/memory). There you can browse its tools and check its quality score.

## Claude Code skill

[`skills/ownmem-memory/SKILL.md`](skills/ownmem-memory/SKILL.md) tells an agent when to search, read and save memory. Copy the folder into `~/.claude/skills/`.

## Coding agents with hooks

Claude Code and Codex can also use the [ownmem CLI](https://github.com/ownmem-ai/cli) (`npm install -g @ownmem/cli`), which loads memory through session hooks instead of MCP calls.

## License

MIT for the files in this repository. ownmem is not affiliated with Anthropic, OpenAI, Google or the other AI providers named here.
