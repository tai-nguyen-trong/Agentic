# Connectivity — who talks to whom?

- **MCP** = *tool connection*: agent ↔ tool.
- **A2A** = *peer connection*: agent ↔ agent.

| | Relation | Counterparty | Exchange unit | State | Example |
|---|---|---|---|---|---|
| **MCP** | agent ↔ tool | tool / server | tool call | stateless per call | Postgres MCP server |
| **A2A** | agent ↔ agent | another agent | task + artifacts | long-running task | delegating a research task |

## Open standards

- **MCP**: [Model Context Protocol](https://modelcontextprotocol.io) — originated at Anthropic, Linux Foundation.
- **A2A**: [Agent2Agent](https://a2a-protocol.org) — originated at Google, Linux Foundation.
