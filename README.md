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

## Pointing Claude Code at another portal

The plugin defaults to the production portal and its sign-in app. Portals that sign in with Amazon Cognito (ADR-044) need that pool's CLI app client, and they reject the `offline_access` scope. Set the three plugin options together:

| Portal | `mcp_url` | `oauth_client_id` | `oauth_scopes` |
|---|---|---|---|
| Production | `https://portal.platform.looporadata.ai/api/mcp` | default | default |
| dev2 | `https://dev2-portal.dev.platform.looporadata.ai/api/mcp` | `5cf331lbkjjo81qb29etji9f07` (`loopora-dev2-users-cli`) | `openid email profile` |
| dev | `https://dev-portal.dev.platform.looporadata.ai/api/mcp` | `4acc0iakdcjr822pjosp6rjibi` (`loopora-dev-users-cli`) | `openid email profile` |

dev and dev2 are paused every night; resume the environment before signing in.
