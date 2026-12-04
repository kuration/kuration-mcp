# Installing the Kuration MCP server (for AI agents)

Kuration is a hosted, remote MCP server. There is nothing to build or run locally.

1. Add this server to the client's MCP configuration:

```json
{
  "mcpServers": {
    "kuration": {
      "type": "http",
      "url": "https://mcp.kurationai.com/mcp"
    }
  }
}
```

2. On first use the client opens a browser window. The user signs in with their Kuration account and approves access.

3. If the client cannot open a browser sign-in, ask the user for a Kuration API key (app.kurationai.com, Settings → API) and send it as a header instead. Never invent a key and never write it to a file that is committed.

```json
{
  "mcpServers": {
    "kuration": {
      "type": "http",
      "url": "https://mcp.kurationai.com/mcp",
      "headers": { "kur-api-key": "<the user's API key>" }
    }
  }
}
```

4. Check the connection by calling `get_profile`, then `list_projects`.

Transport: Streamable HTTP. There is no SSE endpoint and no stdio package.
