# Capability — how can the agent act?

- **Tool / MCP** = *ability*: something the agent can do.
- **Skill** = *know-how*: when and how to use abilities.
- **Command** = *shortcut*: user-triggered entry point.

| | Gives | Trigger | Artifact | Update | Example |
|---|---|---|---|---|---|
| **Tool / MCP** | ability | model, each step | code | redeploy | "Query Jira" |
| **Skill** | know-how | model, when relevant | text | reload | "Release playbook" |
| **Command** | shortcut | user, explicitly | text | reload | "/deploy" |

## Open standards

- **Tool**: [MCP](https://modelcontextprotocol.io) — agent ↔ tool connection.
- **Skill**: [Agent Skills](https://agentskills.io) — the `SKILL.md` format; Linux Foundation.
- **Command**: no open standard — harness-specific (slash commands…).
