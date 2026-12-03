# Loopora Catalog

Search the published Loopora catalog and ask Data Guide about a dataset from Claude, Grok Build, ChatGPT, Gemini, or Copilot. The assistant can look up listings, open a dataset, and ask what it contains. Registration, publishing, and access requests stay in the portal.

The plugin connects to `https://portal.platform.looporadata.ai/api/mcp`. Sign in with your Loopora account.

## Claude Code

```bash
claude plugin marketplace add LooporaData/loopora-catalog
claude plugin install loopora-catalog@loopora-catalog
```

Enable the plugin and sign in when Claude asks.

## Claude on the web

Add a custom connector for `https://portal.platform.looporadata.ai/api/mcp` and sign in.

## Grok Build

```bash
grok plugin install LooporaData/loopora-catalog --trust
```

Sign in when Grok asks.

## ChatGPT, Gemini, and Copilot

Add `https://portal.platform.looporadata.ai/api/mcp` and sign in.

- ChatGPT: Plugins, then add a custom MCP server.
- Gemini: add a custom app by URL.
- Copilot: an admin adds the same URL.
