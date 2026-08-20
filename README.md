# AskBuzz MCP plugin

Thin public plugin that connects Cursor, Claude, and other MCP clients to the hosted AskBuzz server. **This folder is what you publish** — not the AskBuzz application repo.

- **MCP URL:** `https://ask.buzz.ai/mcp`
- **Auth:** OAuth 2.1 (Buzz sign-in). Optional advanced: `Authorization: Bearer <Buzz API token>`
- **Privacy:** https://www.buzz.ai/privacy
- **Docs:** https://ask.buzz.ai (product) · this README for MCP install

## Cursor Marketplace

1. Copy this `plugins/askbuzz` directory into its own **public** GitHub repo (open-source listing requirement).
2. Submit at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).
3. Reviewers connect to `https://ask.buzz.ai/mcp` and complete Buzz OAuth.

Until it is listed, users can add a custom MCP in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "askbuzz": {
      "url": "https://ask.buzz.ai/mcp",
      "auth": {
        "CLIENT_ID": "askbuzz-claude-connector",
        "scopes": ["askbuzz", "offline_access"]
      }
    }
  }
}
```

Then **Customize → MCPs → askbuzz → Authenticate**.

### Linux (`cursor://` / xdg-open)

Fedora/AppImage often has no `cursor://` handler. Install the official Cursor RPM, or register `x-scheme-handler/cursor` (see Cursor Linux docs). Completing OAuth in the same browser session still requires the OS to return the callback to Cursor.

## Claude Connectors / Claude Code

- Claude.ai: **Customize → Connectors → Add custom connector** → `https://ask.buzz.ai/mcp`
- If registration fails: OAuth Client ID `askbuzz-claude-connector` (no secret)
- Claude Code: install this plugin or point `.mcp.json` at the same URL (`oauth: true`)

## What the tools can do

Read: whoami, lists, campaign inspect, search plans.  
Write / paid / send: enrich, people search confirm, create/start campaigns, send replies — hosts should prompt; those tools are marked destructive.

## Support

https://www.buzz.ai · open AskBuzz once while signed in so your Buzz token is linked before connecting MCP.
