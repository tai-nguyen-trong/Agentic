# Control — what must not happen?

- **Permission** = *gate*: declarative yes/no decision.
- **Hook** = *programmable gate*: decision made by code on events.
- **Sandbox** = *fence*: bounds the space the agent runs in.
- **Rule** = *guidance*: text the model reads.

| | Bounds | Enforcement | Needs code | Example |
|---|---|---|---|---|
| **Permission** | *whether* it may act | hard, no conditions | no | "Never read `.env`" |
| **Hook** | *how* it proceeds | hard, with logic | yes | "Lint every edit first" |
| **Sandbox** | *where* it runs | hard, spatial | no | "No host network/filesystem" |
| **Rule** | *how it should behave* | soft, model can ignore | no | "Prefer small functions" |

## Open standards

- **Rules**: [AGENTS.md](https://agents.md) — cross-tool rules format, widely adopted; despite the name it defines *rules for* agents, not an agent.
- **Permissions + hooks**: [ACS](https://owaspacs.org) — a *Guardian* inspects each action and answers `allow` / `deny` / `modify` / `ask` / `defer`. v0.1 preview (Sep 2026).
- **Lifecycle events**: [AgentHooks](https://agenthook.org) — same dispositions on events; reference bus = HookBus.
- **Sandbox**: no open standard — isolation is platform-specific (containers, VMs, jails).
