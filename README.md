# Buzz MCP plugin

Thin public plugin that connects Cursor, Claude, and other MCP clients to the hosted Buzz MCP server. **This repository is what you publish** — not the AskBuzz application.

- **MCP URL:** `https://ask.buzz.ai/mcp`
- **Auth:** OAuth 2.1 (Buzz sign-in; clients send the OAuth access token as Bearer)
- **Privacy:** https://www.buzz.ai/privacy
- **Repo:** https://github.com/my-outreach/AskBuzz-MCP

## Repository layout

```text
buzz-mcp/
├── .claude-plugin/plugin.json   # Claude Code marketplace manifest
├── .cursor-plugin/plugin.json   # Cursor marketplace manifest
├── mcp.json                     # Remote MCP server config (OAuth)
├── plugin.json                  # Shared metadata (Cursor agent-plugins schema)
├── LICENSE                      # MIT
├── CHANGELOG.md
├── README.md
├── SETUP.md
└── assets/logo.svg
```

Validate before submitting:

```bash
claude plugin validate .
```

## Cursor Marketplace

1. Submit this public repo at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).
2. Logo is the Buzz wordmark (`assets/logo.svg`), also at an absolute GitHub raw URL in `plugin.json`.
3. Reviewers connect to `https://ask.buzz.ai/mcp` and complete Buzz OAuth.

Until it is listed, users can add a custom MCP in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "buzz-mcp": {
      "url": "https://ask.buzz.ai/mcp",
      "auth": {
        "CLIENT_ID": "buzz-mcp",
        "scopes": ["askbuzz", "offline_access"]
      }
    }
  }
}
```

Then **Customize → MCPs → buzz-mcp → Authenticate**.

### Linux (`cursor://` / xdg-open)

Fedora/AppImage often has no `cursor://` handler. Install the official Cursor RPM, or register `x-scheme-handler/cursor`. Completing OAuth still requires the OS to return the callback to Cursor.

## Claude Connectors / Claude Code plugin

**Connectors Directory (recommended):** Claude.ai → **Customize → Connectors → Add custom connector** → `https://ask.buzz.ai/mcp`, then complete Buzz OAuth. Use the [Connectors submission portal](https://claude.ai/admin-settings/directory/submissions/new) for a public listing (Team/Enterprise org required).

**Claude Code plugin directory:** Submit at [claude.ai/.../plugins/new](https://claude.ai/admin-settings/directory/submissions/plugins/new) or [platform.claude.com/plugins/submit](https://platform.claude.com/plugins/submit) with this public GitHub repo. Requires `LICENSE`, `CHANGELOG.md`, and a passing `claude plugin validate .`.

- OAuth Client ID: `buzz-mcp` (no secret)
- Claude Code can also load `mcp.json` from this repo for the same URL

## What the tools can do

Read: whoami, lists, campaign inspect, search plans.  
Write / paid / send: enrich, people search confirm, create/start campaigns, send replies — hosts should prompt; those tools are marked destructive.

## Support

https://www.buzz.ai · open AskBuzz once while signed in so your Buzz token is linked before connecting MCP.
