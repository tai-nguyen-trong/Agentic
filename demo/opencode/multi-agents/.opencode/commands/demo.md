---
description: Run the multi-agent workflow for a project, such as /demo password_strength
agent: lead
---

Project name: $1
Project directory: projects/$1

Read `projects/$1/TASK.md` and run the workflow for the project named `$1`.
Pass the exact project name `$1` and project directory `projects/$1` to every `analyst`, `developer`, and `reviewer` subagent launch.

If `$1` is empty or is not a simple project directory name, ask for a valid project name and do not launch subagents. A valid name contains only letters, digits, `_`, or `-`.

Do not implement the feature yourself. Write the final summary in `projects/$1/DEMO.md`.
