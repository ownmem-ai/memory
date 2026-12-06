# Installing the ownmem memory MCP server

ownmem memory is a hosted remote MCP server. There is nothing to build or run locally.

- Endpoint: `https://mcp.ownmem.ai/mcp` (Streamable HTTP)
- Auth: OAuth 2.1 with dynamic client registration and PKCE. No API key or environment variables.
- Requirement: an ownmem account (free) at https://ownmem.ai/chat, with the vault unlocked in an open browser tab when tools run.

## Steps

1. Add the server to the client's MCP settings. For clients that support remote Streamable HTTP servers:

   ```json
   {
     "mcpServers": {
       "ownmem": { "type": "streamableHttp", "url": "https://mcp.ownmem.ai/mcp" }
     }
   }
   ```

   For clients that only support stdio servers, bridge with `mcp-remote` (needs Node.js):

   ```json
   {
     "mcpServers": {
       "ownmem": { "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.ownmem.ai/mcp"] }
     }
   }
   ```

2. On first connection a browser window opens the consent page at `ownmem.ai/chat/connect`. The user signs in (or signs up) and clicks **Allow**. Do not try to complete this step on the user's behalf.
3. Keep an ownmem tab open and unlocked at https://ownmem.ai/chat. Tool calls are relayed to that tab, which decrypts the vault locally; if no tab is open, tools return a message asking the user to open it.
4. Verify with the `vault_status` tool, then call `memory_bootstrap` at the start of a session.

## Tools

`memory_bootstrap`, `memory_search`, `memory_view`, `memory_create`, `memory_str_replace`, `memory_insert`, `vault_status`. There is no delete or rename over MCP.
