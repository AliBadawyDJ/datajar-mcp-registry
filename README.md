# Datajar MCP

[![mcptry](https://mcptry.com/badge/co.datajar/mcp)](https://mcptry.com/servers/co.datajar/mcp)
[![Datajar MCP connector](https://glama.ai/mcp/connectors/co.datajar/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/co.datajar/mcp)

Remote MCP server that connects your AI (Claude, ChatGPT, Codex and others) to your ad accounts, stores and analytics: Meta Ads, Google Ads, TikTok, Snapchat, X, LinkedIn, GA4, Search Console, Shopify, Salla and more.

- Website: https://mcp.datajar.co
- MCP endpoint (Streamable HTTP): `https://mcp.datajar.co/mcp`
- Official MCP Registry name: `co.datajar/mcp`

## Connect

Add `https://mcp.datajar.co/mcp` as a custom connector in your AI app, then sign in with your Datajar account. Setup guide: https://mcp.datajar.co/how-it-works/

### Cline

Nothing to install: Datajar is a hosted remote server. In Cline, open MCP Servers, choose Remote Servers, and add:

- Server name: `datajar`
- Server URL: `https://mcp.datajar.co/mcp`
- Transport: Streamable HTTP

Or add it to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "datajar": {
      "type": "streamableHttp",
      "url": "https://mcp.datajar.co/mcp"
    }
  }
}
```

Then sign in with your Datajar account when asked (OAuth). A free account is enough to start: https://mcp.datajar.co

## Glama

Browse Datajar's tools, check its quality score and test it online on Glama: https://glama.ai/mcp/connectors/co.datajar/mcp

This repository holds the registry metadata (`server.json`) only. The server is hosted by Datajar.
