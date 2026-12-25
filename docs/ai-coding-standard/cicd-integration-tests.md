# CI and integration tests

GitHub Actions and GitLab CI use the same four job names. The `lint` job is [pre-commit's own CI step](https://pre-commit.com/#usage-in-continuous-integration): `pre-commit run --all-files`. The workflow does not restate Ruff, Biome, or Spotless flags. Those live in `.pre-commit-config.yaml`.

[pre-commit.ci](https://pre-commit.ci) is the service the pre-commit GitHub action recommends. It runs on GitHub only. This standard uses `pre-commit/action` on GitHub and the same shell command on GitLab, so a GitLab region runs the same hooks.

![Four stages on both hosts](images/cicd-pipeline.png)

| Job | What it proves | Required to merge |
| --- | --- | --- |
| `lint` | `pre-commit run --all-files`. A hook that rewrites a file fails the job. | Yes |
| `unit` | Logic, with no network and no Docker | Yes |
| `integration` | The code against a real dependency, created for this job | Yes |
| `package` | The artifact built from the tagged commit | Only on a `v*` tag |

`package` is not a required status check. It does not run on a merge request, so a branch-protection rule that waits for it will wait forever.

The test commands come from the language page. `lint` is the same command everywhere.

| Language | Unit and integration |
| --- | --- |
| Python | [python.md](python.md) |
| TypeScript and JavaScript | [typescript-javascript.md](typescript-javascript.md) |
| Java | [java.md](java.md) |

The workflows below are the Python reference. Copy the job names, the rules, and the permissions. Keep `lint` as pre-commit. Replace the unit and integration scripts with the other language's table, and install that language's toolchain first when its hooks are `language: system`.

## What counts as an integration test

An integration test runs the code under test against a dependency in another process: a database, a queue, a browser, or an HTTP service. The job starts that dependency and destroys it before the job exits. [Testcontainers](https://testcontainers.com/) is the library those projects already publish for this.

A test that stubs that dependency is a unit test, and it runs in `unit`.

| | Unit | Integration |
| --- | --- | --- |
| Python | `tests/`, excluding `tests/integration/` | `tests/integration/` |
| TypeScript | `*.test.ts`, excluding `*.integration.test.ts` | `*.integration.test.ts` |
| Java, Maven | Surefire: `*Test.java`, `Test*.java`, `*Tests.java` | Failsafe: `*IT.java`, `IT*.java`, `*ITCase.java` |
| Java, Gradle | `src/test`, task `test` | `src/integrationTest`, task `integrationTest` |

The merge-request integration job should finish within 15 minutes. A suite that needs longer runs in the nightly job, marked slow by that repository's test tool, and the merge request still runs the 15-minute set.

## Rules for every region

1. The dependency is created inside the job. Testcontainers is the default. A `compose.ci.yaml` in the repository is the fallback when Testcontainers does not fit, and the job tears it down.
2. The job has a Docker daemon. GitHub-hosted runners provide one. A GitLab runner for this stage is tagged so that it provides one too.
3. A failing test blocks the merge. The author may re-run `integration` once when a container failed to start. GitLab's `retry` below covers runner failures only, so a red test stays red. A loop of automatic retries is not part of the standard.
4. A flaky test can be quarantined only with an issue link and a 14-day expiry. Until it is fixed or the two weeks end, it runs in the nightly job. The nightly job goes red when the expiry passes.
5. Publish JUnit XML from `unit` and `integration`, so both hosts show the same kind of test report.
6. The scheduled pipeline is 18:00 UTC, Monday to Friday, on `develop`. The default branch is `develop`, which is what makes the host scheduler land there. See [Git branching](git-branching.md).
7. If the service has schema migrations, the nightly run applies them to the disposable database.
8. The `package` job builds the commit that the tag points at. It does not rebuild from a later `master`.

A shared regional database is not an integration target. Two pipelines writing to it will interfere, and a red build will be hard to attribute.

## GitHub Actions

Reference workflow for a Python repository. The lint steps are the ones in the [pre-commit/action](https://github.com/pre-commit/action) README for `v3.0.1`: checkout, setup-python, then the action. There is no `@v3` tag of that action. Pin `@v3.0.1`. `actions/checkout@v4`, `astral-sh/setup-uv@v5`, and `actions/upload-artifact@v4` are the majors this proposal already uses for the test jobs. Bump a major in the platform template, then roll it out.

The action runs `pre-commit run --show-diff-on-failure --color=always --all-files` and fails when a hook changes a file.

```yaml
name: ci

on:
  pull_request:
  push:
    branches: [develop, master, "release/**", "hotfix/**"]
    tags: ["v*"]
  schedule:
    - cron: "0 18 * * 1-5"

permissions:
  contents: read

jobs:
  lint:
    name: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v3
      - uses: pre-commit/action@v3.0.1

  unit:
    name: unit
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
        with:
          python-version: "3.14"
      - run: uv sync --frozen
      - run: uv run pytest tests --ignore=tests/integration --junitxml=unit.xml
      - if: always()
        uses: actions/upload-artifact@v4
        with:
          name: unit-junit
          path: unit.xml

  integration:
    name: integration
    needs: unit
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
        with:
          python-version: "3.14"
      - run: uv sync --frozen
      - run: uv run pytest tests/integration --junitxml=integration.xml
      - if: always()
        uses: actions/upload-artifact@v4
        with:
          name: integration-junit
          path: integration.xml

  package:
    name: package
    if: startsWith(github.ref, 'refs/tags/v')
    needs: integration
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Publish ${GITHUB_SHA}. Build from this commit only."
```

Set the required status checks on `master` and `develop` to the job names `lint`, `unit`, and `integration`.

In the repository settings, allow one retry on the `integration` job (Actions re-run, or the runner's retry, limited to one). A blanket `retry: 5` hides a real failure.

TypeScript installs Node 26 and pnpm and runs `pnpm install --frozen-lockfile` before `pre-commit/action@v3.0.1`, because `biome ci` and `tsc` are `language: system` hooks. The unit and integration scripts are the two Vitest commands from the TypeScript page. Java installs Temurin 25, then runs the same action. The unit and integration scripts are `./gradlew --no-daemon test` and `integrationTest`, or the Maven Failsafe pair. Keep the job names.

## GitLab CI

Same stages, same names. The lint script is the one in pre-commit's CI instructions. A merge-request pipeline is the one that must pass. The `workflow` rules keep a push and a merge request from running two pipelines for the same commit.

```yaml
stages: [lint, unit, integration, package]

workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "develop"
    - if: $CI_COMMIT_BRANCH == "master"
    - if: $CI_COMMIT_BRANCH =~ /^release\//
    - if: $CI_COMMIT_BRANCH =~ /^hotfix\//
    - if: $CI_COMMIT_TAG =~ /^v/
    - if: $CI_PIPELINE_SOURCE == "schedule"

lint:
  stage: lint
  image: python:3.14-bookworm
  script:
    - pip install pre-commit
    - pre-commit run --all-files

unit:
  stage: unit
  image: python:3.14-bookworm
  interruptible: true
  before_script:
    - curl -LsSf https://astral.sh/uv/install.sh | sh
    - export PATH="$HOME/.local/bin:$PATH"
    - uv python install 3.14
    - uv sync --frozen
  script:
    - uv run pytest tests --ignore=tests/integration --junitxml=unit.xml
  artifacts:
    when: always
    reports:
      junit: unit.xml

integration:
  stage: integration
  image: python:3.14-bookworm
  tags: [docker]
  retry:
    max: 1
    when: runner_system_failure
  before_script:
    - curl -LsSf https://astral.sh/uv/install.sh | sh
    - export PATH="$HOME/.local/bin:$PATH"
    - uv python install 3.14
    - uv sync --frozen
  script:
    - uv run pytest tests/integration --junitxml=integration.xml
  artifacts:
    when: always
    reports:
      junit: integration.xml

package:
  stage: package
  image: python:3.14-bookworm
  rules:
    - if: $CI_COMMIT_TAG =~ /^v/
  script:
    - echo "Publish $CI_COMMIT_SHA. Build from this commit only."
```

The runner tag `docker` means a runner that exposes a Docker daemon to Testcontainers. Schedule a pipeline on `develop` at `0 18 * * 1-5`, UTC.

Protected branches require a successful pipeline. Approvals and merge-commit settings are in [Git branching](git-branching.md).

For TypeScript, the lint image needs Node 26 and pnpm on `PATH` as well as Python, because the Biome and `tsc` hooks call `pnpm exec`. Enable Corepack and run `pnpm install --frozen-lockfile` before `pre-commit run --all-files`. The test image is `node:26-bookworm`. For Java, the lint image needs a JDK so `./gradlew` or `mvn` can run, plus Python so pre-commit can install. The test image is `eclipse-temurin:25-jdk`. The `docker` tag stays on `integration`.

## Nightly extras

The scheduled pipeline runs `lint`, `unit`, and `integration` again on `develop`. Add the migration command to that pipeline when the service has migrations:

```bash
# Python example, against the database Testcontainers or Compose just started
uv run alembic upgrade head
```

Use the tool the service already has (Alembic, Flyway, Liquibase, Prisma). The migration runs against the disposable database only.

A test quarantined with an issue link is excluded from the merge-request `integration` job and included in this nightly run. The issue records the expiry date, fourteen days from the quarantine. When that date passes, the nightly job fails until the test is back in the merge-request job or deleted.

## A later step: contracts between services

When two services in different regions share an API, publish the OpenAPI (or equivalent) schema from the provider and diff it in the consumer's `lint` job. That diff is a cheap guard against a silent break. It is the step after the integration job above is required everywhere. It is not a substitute for the integration job, which still runs the provider's own code against a real dependency.

## Adoption

1. Add the four jobs. `lint` is `pre-commit run --all-files`. Protect `develop` and `master` with `lint`, `unit`, and `integration`.
2. Move any test that needs a real dependency into the integration path, and point it at a container.
3. Turn on the nightly schedule at 18:00 UTC.
4. Add `package` on `v*` tags when the service publishes an artifact.

Until step 2 is done, a repository may document a dated exception in its README: the integration job is present, and the tests that still need a shared database are listed with the date they will move. The exception expires with the 90-day window in the [index](../../README.md).
