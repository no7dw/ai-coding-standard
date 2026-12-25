# ai-coding-standard

Proposal for every region. GitHub and GitLab follow the same rules.

| | |
| --- | --- |
| Status | Proposal, for review |
| Date | 25 December 2026 |
| Applies to | Every region and every new repository |
| Hosts | GitHub and GitLab |
| Languages in this version | Python, TypeScript / JavaScript, Java |

Each rule names a practice that already has a widely used tool, and then uses that tool's own defaults. A region keeps its tracker and its host. It uses the same branch types, the same hooks, and the same CI stage names.

![One delivery path for every region](docs/ai-coding-standard/images/delivery-path.png)

## Decisions

| Topic | Decision | Detail |
| --- | --- | --- |
| Branching | git-flow, run with the git-flow AVH CLI | [`git-branching.md`](docs/ai-coding-standard/git-branching.md) |
| Production branch | `master` | Rename GitHub's default `main` at creation |
| Default branch | `develop` | New clones and the nightly job start here |
| History | Merge commit (`--no-ff`) | Squash and rebase merges stay off |
| Python | 3.14, uv, Ruff's defaults, mypy `--strict` | [`python.md`](docs/ai-coding-standard/python.md) |
| TypeScript / JavaScript | Node.js 26 LTS, pnpm, Biome using Prettier's defaults | [`typescript-javascript.md`](docs/ai-coding-standard/typescript-javascript.md) |
| Java | 25 LTS, google-java-format via Spotless, the build tool's own integration split | [`java.md`](docs/ai-coding-standard/java.md) |
| After the code works | Code Simplifier, then Code Reviewer | [`code-simplify-agent.md`](docs/ai-coding-standard/code-simplify-agent.md) |
| Agent instructions | One root `AGENTS.md`, the [agents.md](https://agents.md) format | [`agents.md`](docs/ai-coding-standard/agents.md) |
| CI lint | `pre-commit run --all-files` | [`cicd-integration-tests.md`](docs/ai-coding-standard/cicd-integration-tests.md) |
| CI stages | `lint`, `unit`, `integration`, `package` | Same page |

![Same gate for Python, TypeScript, and Java](docs/ai-coding-standard/images/language-gates.png)

## What stays the same in every region

- Branch names from the git-flow CLI, and the direction they merge.
- A merge commit on `develop` and on `master`. Direct pushes stay closed.
- One [pre-commit](https://pre-commit.com) config. The `lint` job runs that config with `pre-commit run --all-files`. The workflow does not restate linter flags.
- Job names are `lint`, `unit`, `integration`, and `package`.
- An integration test starts its own database, queue, or service and removes it with the job.
- When the Code Simplifier's own triggers apply, the author runs that skill, then the Code Reviewer, then asks a human to review.
- One root `AGENTS.md` in the [agents.md](https://agents.md) format. The commands in it match the language page.

## How to read this

1. [Git branching](docs/ai-coding-standard/git-branching.md) for the model, the CLI, tags, and merge rules.
2. The language page for the repository files: [Python](docs/ai-coding-standard/python.md), [TypeScript and JavaScript](docs/ai-coding-standard/typescript-javascript.md), or [Java](docs/ai-coding-standard/java.md).
3. [Code Simplifier and Code Reviewer](docs/ai-coding-standard/code-simplify-agent.md) for the step between "tests pass" and "please review".
4. [CI and integration tests](docs/ai-coding-standard/cicd-integration-tests.md) for the pipeline that both hosts run.
5. [AGENTS.md](docs/ai-coding-standard/agents.md) for the file every repository commits so coding agents share one set of commands.

Each language page is enough to set up a repository on its own. This page is the index and the decision list.

## Ignore files

Copy the language template from [github/gitignore](https://github.com/github/gitignore) and keep it unchanged:

| Language | Template |
| --- | --- |
| Python | [Python.gitignore](https://github.com/github/gitignore/blob/main/Python.gitignore) |
| TypeScript / JavaScript | [Node.gitignore](https://github.com/github/gitignore/blob/main/Node.gitignore) |
| Java | [Java.gitignore](https://github.com/github/gitignore/blob/main/Java.gitignore) |

Append a line from the block below only when that template does not already ignore the name. Python.gitignore already ignores `.env`. Node.gitignore already ignores `.env`, `.env.*`, and keeps `!.env.example`. Java.gitignore has none of these names.

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
credentials.json
secrets/
```

`.env.example` may be committed. It holds names and dummy values. A Gradle repository also adds `!gradle/wrapper/gradle-wrapper.jar` under the template's `*.jar` rule, so the wrapper jar that Gradle tells you to commit stays in Git.

Secret scanning in the hook and in `lint` is there so a skipped local hook still cannot merge a key.

## Proposed rollout

1. Platform publishes three template repositories, one per language, containing the files in the language pages, and a host-settings checklist from the Git page.
2. A new repository is created from the matching template.
3. An existing repository adopts protection and the four CI stage names first, then the hooks, then the integration job.
4. A change to the standard is a merge request into `develop` on this repository. Every region uses this document.

Suggested window for existing repositories: branch protection and the `lint` / `unit` / `integration` jobs within 30 days of acceptance, hooks and integration tests within 90 days. New repositories follow the standard on the day they are created.

## Exception

A service that deploys continuously and keeps a single production version may ask to use a one-branch flow. Vincent Driessen made the same distinction in his March 2020 note: continuous delivery of one version can use a simpler flow, and versioned software that must patch production keeps git-flow. The request names the service, the reason, and the approving platform owner, and it is recorded in that repository's README. Hooks, human review, and the four CI stages stay in place. The default, when nobody has approved an exception, is this document.
