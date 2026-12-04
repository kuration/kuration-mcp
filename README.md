<p align="center"><img src="assets/logo-400.png" width="96" alt="Kuration"></p>

# Kuration MCP server

Data infrastructure for AI agents: build the B2B database that doesn't exist yet, then work it from the assistant you already use.

Off-the-shelf databases are thin outside the US and Europe. Kuration builds company and people data from the sources where it actually lives (government registries, trade show exhibitor lists, industry directories, maps, job boards and the open web), with a focus on MENA, APAC and Africa and on physical-trade sectors such as events, manufacturing and real estate.

Connect your Kuration workspace and your assistant can:

- **Build** a list from a source: a registry, a directory, a show, a map search, a file or any web page
- **Research** every row with AI agents: answer any question about a company, with the source
- **Find people and contacts**: decision makers, emails, phone numbers
- **Clean and qualify**: filter, deduplicate, compare lists, score against your ideal customer profile
- **Watch for change**: re-run columns on a schedule to catch hiring, news and job changes
- **Act**: push to your CRM, start an outreach sequence, read and answer replies

Everything runs inside your own workspace, under your sign-in.

This repository holds the connection details for the hosted server. The server is remote: there is nothing to install or run.

| | |
|---|---|
| Server URL | `https://mcp.kurationai.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth (sign in with your Kuration account), or an API key |
| Registry name | `com.kurationai/kuration` |
| Docs | https://docs.kurationai.com/developers/mcp/ |

## What you need

A Kuration account ([app.kurationai.com](https://app.kurationai.com)) on a plan that includes API/MCP access.

## Connect

In any assistant that accepts a custom MCP server, paste the server URL and sign in when the browser opens. Step-by-step instructions for each assistant are in the app under **Settings → MCP**.

| Assistant | Where to add it |
|---|---|
| Claude | Customize → Connectors → Add custom connector |
| ChatGPT | Add a custom connector (developer mode) |
| Perplexity | Plugins → Add custom → Add MCP connector → Remote |
| Mistral Le Chat | Connectors → Add Connector → Custom MCP Connector |
| Grok | grok.com/connectors → New Connector → Custom |
| Manus | Connectors → Create → Add MCP by URL |
| Microsoft Copilot Studio | Tools → Add tool → Model Context Protocol |

### Clients that use a config file (Cursor, VS Code, Claude Code, Cline and others)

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

Claude Code:

```bash
claude mcp add --transport http kuration https://mcp.kurationai.com/mcp
```

### With an API key

For automation, or a client that cannot open a browser sign-in, create a key in the app under **Settings → API** and send it as a header:

```json
{
  "mcpServers": {
    "kuration": {
      "type": "http",
      "url": "https://mcp.kurationai.com/mcp",
      "headers": { "kur-api-key": "YOUR_API_KEY" }
    }
  }
}
```

Keep the key out of files you commit.

## What you can ask

- List my Kuration projects and tell me which ones have rows without an email.
- Build a list of medical device distributors in Saudi Arabia.
- Add a column to my Dubai exhibitors list that finds each company's procurement lead.
- Which rows in my Lagos manufacturers list score above 80? Push them to HubSpot.

## Tools

The server exposes tools for projects and rows, list builders, enrichment columns, filters, deduplication, scoring, CRM export, sequences and the inbox. The full list with parameters: https://docs.kurationai.com/developers/mcp-tools/

Every tool returns JSON: `{"ok": true, "data": ...}` or `{"ok": false, "code": ..., "detail": ...}`. Each tool carries a title and read-only / destructive hints so clients can ask before a change.

Runs use your workspace's credits. Ask the assistant to preview a large run before starting it.

## Privacy and support

- Privacy policy: https://kurationai.com/privacy
- Terms: https://kurationai.com/terms
- Support: support@kuration.ai

## Licence

The files in this repository are MIT licensed. Use of the Kuration service is governed by its [terms](https://kurationai.com/terms).
