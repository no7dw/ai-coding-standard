# AGENTS.md

Every repository commits one [AGENTS.md](https://agents.md) at its root. The file is the README for coding agents. [agents.md](https://agents.md) is the open format, stewarded by the Agentic AI Foundation under the Linux Foundation. Codex, Cursor, Copilot, Gemini CLI, Jules, Zed, and the other agents listed on that site read it.

README.md stays the page for people. AGENTS.md holds the commands and boundaries an agent needs and a human would skip.

The format has no required fields and no frontmatter. It is standard Markdown. Use the headings below. They match the example on agents.md.

## One file

| Rule | What to do |
| --- | --- |
| Location | `AGENTS.md` at the repository root. Commit it. |
| Nested files | Add `AGENTS.md` inside a package only when that package's commands differ. The closest file to the edited path wins. |
| Conflicts | A direct user message overrides the file. |
| Other tool files | Point them at this file. Aider's `read: AGENTS.md` and Gemini CLI's `context.fileName` are the settings those tools publish. A second copy of the rules, under another filename, goes stale. |
| Secrets | The file is read by every agent and is safe to publish. Credentials stay out of it. |
| Length | Agents read the whole file on every task. Keep a line only when it changes what the agent does. |

This repository's own file is [`/AGENTS.md`](../../AGENTS.md).

## What the file contains

Copy the commands from the language page. Write the exact command, including the package manager. An agent will run the commands you list and will try to fix failures before it stops.

```markdown
# AGENTS.md

<One sentence: what this repository does.>

## Dev environment tips

- Install: `<command from the language page>`
- Lint: `pre-commit run --all-files`
- Unit: `<unit command>`
- Integration: `<integration command>`
- Single test: `<the runner's own filter, for the file you changed>`

## Testing instructions

- Run the unit command for the code you changed. Fix failures before you stop.
- Run the integration command when the change talks to a database, queue, or other process. Use Testcontainers. Do not point tests at a shared regional database.
- Add or update a test for the behavior you change.

## PR instructions

- Start from an up-to-date `develop`: `git flow feature start <name>`.
- Commit subjects follow Conventional Commits. The commit-msg hook checks them.
- Open the merge request into `develop`. The host creates the merge commit.
- When the Code Simplifier skill is available and its triggers apply, run it, re-run the unit tests, then run the Code Reviewer. A human still approves. See code-simplify-agent.md.

## Security

- Do not commit secrets. `.env.example` holds names and dummy values.
- Do not bypass the hook with `--no-verify`. CI runs the same pre-commit config.
```

Replace the placeholders. Delete a section that does not apply. Do not paste the language page, the git-flow essay, or a directory tour. Those already live in this standard, and the agent can open them.

| Placeholder | Source |
| --- | --- |
| Install, unit, integration, single test | [Python](python.md), [TypeScript and JavaScript](typescript-javascript.md), or [Java](java.md) |
| Lint | `pre-commit run --all-files` on every language |
| Branch and commits | [Git branching](git-branching.md) |
| Simplify, then review | [Code Simplifier and Code Reviewer](code-simplify-agent.md) |
| Containers and job names | [CI and integration tests](cicd-integration-tests.md) |

## What stays out

- A second style guide. Formatters already enforce Ruff's defaults, Prettier's defaults through Biome, or Google Java Style through Spotless.
- A version number that the lockfile or the hook `rev` already pins.
- Generated files, migration history, and architecture that the tree shows.
- Credentials, production URLs, and customer data.

When an agent repeats a mistake, add the command or boundary that would have prevented it. When a line no longer changes the agent's behavior, delete it.

## Setup

1. Add the root file with the real commands before the first feature branch.
2. In a repository with more than one deployable, add a nested `AGENTS.md` only in the package whose commands differ.
3. A change to the company shape of the file is a merge request into `develop` on this repository. A service updates its own commands in its own file.
