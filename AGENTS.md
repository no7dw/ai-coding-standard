# AGENTS.md

This repository is the ai-coding-standard proposal. It is Markdown and diagrams. There is no application to build.

Humans start at [README.md](README.md). That file is the decision list. Language pages and diagrams stay in `docs/ai-coding-standard/`.

This file follows [agents.md](https://agents.md). It is standard Markdown. The closest `AGENTS.md` to an edited file wins. A user message in the chat overrides this file.

## Dev environment tips

- Edit the page that owns the rule. The index is the decision list. Language pages hold the repository files. Do not restate a linter flag in a second page.
- Diagrams that we draw have an SVG source next to the PNG. Edit the SVG, then render:

```bash
/opt/homebrew/bin/rsvg-convert -w 2000 docs/ai-coding-standard/images/<name>.svg -o docs/ai-coding-standard/images/<name>.png
```

- Leave `docs/ai-coding-standard/images/git-branching-model.png` and `docs/ai-coding-standard/images/git-merge-no-ff.png` byte-for-byte as downloaded. They are Vincent Driessen's figures under CC BY-SA 4.0. The attribution stays next to them in `git-branching.md`.
- Pin a tool version only when a release page confirms it. Otherwise name the project and say the platform template pins the current stable release.
- A new rule names the upstream tool and uses that tool's default. The map is in the index.

## Testing instructions

There is no test suite. Before finishing a docs change:

- Every Markdown image points at an `images/*.png` that exists.
- A changed SVG has a re-rendered PNG, and the words in the PNG match the SVG.
- Branch examples use `feature/<name>`, `release/<version>`, and `hotfix/<version>`.
- CI lint stays `pre-commit run --all-files`. Workflows do not grow a second copy of the linter flags.

## PR instructions

- Branch from `develop` with `git flow feature start <name>`.
- Commit subjects follow [Conventional Commits](https://www.conventionalcommits.org/).
- Open the merge request into `develop`. The host makes the merge commit.
- Do not commit, push, or open a merge request unless the user asks.
- Do not scaffold a template repository unless the user asks.

## Security

- Do not put credentials, tokens, or private host names in any file in this repository.
- `.env.example` in the standard holds names and dummy values only.

## Where the service rules live

An agent changing a service follows that service's `AGENTS.md`. The shape of that file is [docs/ai-coding-standard/agents.md](docs/ai-coding-standard/agents.md).
