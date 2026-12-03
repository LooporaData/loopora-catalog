# Loopora Catalog

Search the published Loopora catalog and ask Data Guide about a dataset from Claude, Grok Build, ChatGPT, Gemini, or Copilot. The assistant can look up listings, open a dataset, and ask what it contains. Registration, publishing, and access requests stay in the portal.

The plugin connects to `https://portal.platform.looporadata.ai/api/mcp`. Sign-in is the Loopora account. The assistant receives catalog metadata and Data Guide's answer.

## Claude Code

```bash
claude plugin marketplace add LooporaData/loopora-catalog
claude plugin install loopora-catalog@loopora-catalog
```

Enable the plugin and sign in when Claude asks.

## Claude on the web

Add a custom connector for `https://portal.platform.looporadata.ai/api/mcp` and sign in.

## Grok Build

Grok Build loads `plugin.json`, `mcp.json`, and `skills/` from this repository. On grok.com, open Connectors, choose Custom, and enter:

- MCP URL: `https://portal.platform.looporadata.ai/api/mcp`
- Client id: the Loopora production CLI app
- Authorize URL: the production Auth0 `/authorize` endpoint
- Token URL: the production Auth0 `/oauth/token` endpoint
- No client secret

The redirect `https://grok.com/connectors-oauth-exchange-code/` is registered on that client.

## ChatGPT, Gemini, and Copilot

Point them at `https://portal.platform.looporadata.ai/api/mcp` and sign in with OAuth.

- ChatGPT: Plugins, then add a custom MCP server.
- Gemini: add a custom app by URL.
- Gemini Enterprise and Microsoft 365 Copilot: an admin registers OAuth against the same URL. Gemini Enterprise's redirect is `https://vertexaisearch.cloud.google.com/oauth-redirect`.
