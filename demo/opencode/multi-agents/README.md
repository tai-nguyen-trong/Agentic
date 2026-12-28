# Multi Agents

Beginner-friendly experiments with OpenCode multi-agent systems. The goal is to develop software by giving each agent one understandable job.

## Available projects

Each project has a task in `projects/<name>/TASK.md`:

| Project name | Task |
| --- | --- |
| `password_strength` | Score a password from 0 to 4 |
| `temperature_converter` | Convert between Celsius and Fahrenheit |
| `meter_mile` | Convert between meters and miles |
| `word_count` | Count whitespace-separated words |
| `shopping_cart` | Calculate a discounted cart total |
| `palindrome_checker` | Check whether text is a palindrome |
| `grade_calculator` | Convert a numeric score to a letter grade |
| `fibonacci` | Return the nth Fibonacci number |

The projects currently use Python's standard library and `unittest`, so the same agent workflow can be reused. Generated files are ignored by each project's `.gitignore`; the task files remain visible in Git.

## How the project name is passed

Run the command with a project name:

```text
/demo password_strength
```

The command expands to a prompt containing:

```text
Project name: password_strength
Project directory: projects/password_strength
```

The Lead reads that prompt and includes the **actual project name and directory in every subagent launch**. The Analyst, Developer, and Reviewer also receive the project name in their own prompts. They do not inherit a hidden project variable.

The workflow is:

```text
Lead -> Analyst -> Developer -> Reviewer -> Lead
```

- **Lead** coordinates the work and writes `DEMO.md`.
- **Analyst** writes `REQUIREMENTS.md` and `DESIGN.md`.
- **Developer** writes the requested Python code and unit tests.
- **Reviewer** checks the result and writes `REVIEW.md` without changing the code.

## Run it interactively

From the repository root, enter the demo directory and start OpenCode:

```sh
cd demo/opencode/multi-agents
opencode
```

Then try any of these commands:

```text
/demo password_strength
/demo temperature_converter
/demo meter_mile
/demo word_count
/demo shopping_cart
/demo palindrome_checker
/demo grade_calculator
/demo fibonacci
```

If the project name is missing or invalid, the Lead asks for a valid name instead of launching subagents.

## Verify tests

After running a project, its tests can be run from `demo/opencode/multi-agents`. For example:

```sh
python3 -m unittest discover -s projects/temperature_converter -p "test_*.py" -v
```

## Add another project

Create `projects/<name>/TASK.md` with a small, exact contract, examples, constraints, and expected file names. Add the same `.gitignore` used by the existing projects if generated outputs should stay ignored. Then run:

```text
/demo <name>
```

