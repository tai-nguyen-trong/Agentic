# Execution — who does the work?

- **Agent** = the *worker*: brain, model, permissions, own context.
- **Workflow** = the *railway*: steps that branch on results, no judgment.
- **CI/CD** = the *machine*: fixed steps, no judgment.

| | Judgment | Context | Triggered by | Change cost | Example |
|---|---|---|---|---|---|
| **Agent** | full | own session | user / delegation | prompt edit | OpenCode, Claude Code |
| **Workflow** | branch-only | fixed steps | event / queue | edit graph | Temporal, n8n, LangGraph |
| **CI/CD** | none | fresh runner | push / schedule | config file | GitHub Actions, GitLab CI |
