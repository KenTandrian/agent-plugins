# Ghostfolio Agent Plugin

A portable [Agent Plugins](https://agent-plugins.org/) (`v1.1.0`) package for [Ghostfolio](https://github.com/ghostfolio/ghostfolio) wealth management MCP servers.

> **Why MCP-only?** Ghostfolio's built-in MCP server instructions and tool descriptions already cover permission tiers, `search-asset-profiles` lookup, `import-activities` deduplication/error recovery, and ROAI/FX performance semantics. No redundant skills are bundled.

## Setup

### Ghostfolio Cloud (`https://ghostfol.io/mcp`)
`mcp.json` connects to Ghostfolio Cloud over Streamable HTTP with OAuth 2.1. Sign in when prompted by your MCP client.

### Self-Hosted Ghostfolio (`https://<your-domain>/mcp`)
Agent Plugins `1.1.0` `mcp.json` does not yet support parameterized remote URLs. If you self-host Ghostfolio:
1. Enable MCP (`ENABLE_FEATURE_MCP=true`) and OAuth (`ENABLE_FEATURE_MCP_OAUTH=true`) on your instance.
2. Configure `https://<your-domain>/mcp` in your client's MCP configuration and authenticate via OAuth.
3. Disable or ignore this plugin's default Cloud MCP entry if installed alongside your self-hosted server.
