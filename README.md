# Loopora Catalog

A signed-in user can search the published catalog and ask Data Guide from Claude, Grok Build, ChatGPT, Gemini, or Copilot. The assistant receives catalog metadata and Data Guide's answer. Registration, publishing, and access requests stay in the portal.

The published server is `https://portal.platform.looporadata.ai/api/mcp`. Dev, dev2, and staging use the same path on that environment's portal host. Production does not serve this route yet. For a dev connector, use `https://portal.dev.platform.looporadata.ai/api/mcp`.

Sign-in is OAuth. The token is issued for the MCP URL as its audience, and the portal rejects that token on every other route.

## Claude Code

```bash
claude plugin marketplace add LooporaData/loopora-catalog
claude plugin install loopora-catalog@loopora-catalog
```

The `@loopora-catalog` suffix is the marketplace name in `.claude-plugin/marketplace.json`. It is separate from the `looporadata` marketplace used by `claude-wcag-audit`.

## Claude on the web

Add a custom connector with the MCP URL and sign in. This repository is not submitted to Anthropic's plugin directory.

## Grok Build

Grok Build loads `plugin.json`, `mcp.json`, and `skills/`. A Grok chat user can also paste the MCP URL at grok.com/connectors → Custom. Use the pre-registered PKCE client, the Auth0 authorize and token URLs, and no client secret. The redirect is `https://grok.com/connectors-oauth-exchange-code/`.

## ChatGPT, Gemini, and Copilot

Point them at the same MCP URL.

- ChatGPT: Plugins → add a custom MCP server, OAuth.
- Gemini: add a custom app by URL.
- Gemini Enterprise and Microsoft 365 Copilot: an admin registers OAuth against the same URL. Gemini Enterprise's redirect is `https://vertexaisearch.cloud.google.com/oauth-redirect`.

Client ID Metadata Documents stay off until Auth0 Rules are migrated to Actions.
