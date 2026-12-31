# Sure Agent Plugin

A portable [Agent Plugins](https://agent-plugins.org/) (`v1.1.0`) package for [Sure](https://github.com/we-promise/sure) personal finance MCP servers.

## Included Skills

| Skill | Purpose |
|---|---|
| `sure-checkup` | Verify per-account ledger freshness before quoting balances or spending, surface `get_insights` and `get_bill_audit`, and avoid multi-currency / sparse-period / holdings reporting traps. |
| `sure-reconcile` | End-to-end monthly statement backfill and close: statements over alerts, Vault vs. AI draft vs. idempotent `create_transaction`, immediate transfer linking, batched unknown payees, credit card cycle math, and a reconcile-to-zero gate. |
| `sure-maintain` | Cross-tool rules and bills maintenance: auto-linking recurring transfers via `set_as_transfer_or_payment`, protecting closed months with `effective_date`, and reconciling `get_bill_audit` findings against ledger freshness. |

## Setup

### Sure Cloud (`https://app.sure.am/mcp`)
`mcp.json` connects to Sure Cloud over Streamable HTTP with OAuth 2.1. Sign in when prompted by your MCP client.

### Self-Hosted Sure (`https://<your-domain>/mcp`)
Agent Plugins `1.1.0` `mcp.json` does not yet support parameterized remote URLs. If you self-host Sure:
1. Configure your self-hosted MCP endpoint (`https://<your-domain>/mcp`) in your client's MCP configuration and authenticate via OAuth.
2. Disable or ignore the plugin's default `sure` Cloud MCP entry while keeping the bundled skills active.
