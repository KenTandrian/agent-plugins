# Agent Plugins

Portable [Agent Plugins](https://agent-plugins.org/) (`v1.1.0`) for third-party MCP servers.

## Plugins

| Plugin | Path | MCP Server | Skills | Description |
|---|---|---|---|---|
| **Ghostfolio** | [`plugins/ghostfolio`](./plugins/ghostfolio) | `https://ghostfol.io/mcp` (OAuth 2.1, or self-hosted) | *(MCP-only)* | Wealth management MCP connection for [Ghostfolio](https://github.com/ghostfolio/ghostfolio) (portfolio, performance, activities, watchlist, trade imports). |
| **Sure** | [`plugins/sure`](./plugins/sure) | `https://app.sure.am/mcp` (OAuth 2.1, or self-hosted) | `sure-checkup`, `sure-reconcile`, `sure-maintain` | Ledger freshness audits, monthly statement reconciliation, transfer linking, and safe rule/bill maintenance for [Sure](https://github.com/we-promise/sure). |

## Validation

Validate any plugin locally or directly from GitHub with Antigravity CLI:

```bash
agy plugin validate --strict ./plugins/ghostfolio
agy plugin validate --strict ./plugins/sure
```

## License

[MIT](./LICENSE)
