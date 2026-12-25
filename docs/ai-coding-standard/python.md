# Python

New Python repositories use Python 3.14, a `src` layout, [uv](https://docs.astral.sh/uv/), [Ruff](https://docs.astral.sh/ruff/) at its own defaults, and [mypy](https://mypy.readthedocs.io/) `--strict`. Ruff is the formatter and the linter. The hook is the official [ruff-pre-commit](https://github.com/astral-sh/ruff-pre-commit) repository. CI runs that same pre-commit config.

![Where Python sits in the shared gate](images/language-gates.png)

| | |
| --- | --- |
| Runtime | Python 3.14, pinned in `.python-version` and `requires-python` |
| Environment | uv, with `uv.lock` committed |
| Format and lint | Ruff, via `astral-sh/ruff-pre-commit` at `v0.17.8`. Defaults left in place. The formatter's line length is 88, the Black-compatible default. |
| Types | mypy `--strict`, via [pre-commit/mirrors-mypy](https://github.com/pre-commit/mirrors-mypy) |
| Tests | pytest. Integration tests live in `tests/integration/` |
| Hook | [pre-commit](https://pre-commit.com) 4 or newer |

PEP 8 remains the language style. Ruff's formatter is the tool that applies it, at Ruff's published defaults. An editor format-on-save uses the Ruff extension, so the buffer matches the hook before the commit.

## Repository layout

```text
pyproject.toml
uv.lock
.python-version          # contains: 3.14
.gitignore               # github/gitignore Python.gitignore, plus the secret lines it lacks
.editorconfig
.pre-commit-config.yaml
src/<package>/
tests/
  test_export.py
  integration/
    test_export_store.py
```

## `pyproject.toml`

Leave Ruff's lint and format defaults alone. `requires-python` tells Ruff the target. `src` is the setting Ruff documents for a `src` layout.

```toml
[project]
name = "example-service"
version = "0.1.0"
requires-python = ">=3.14"
dependencies = []

[dependency-groups]
dev = [
  "ruff==0.17.8",
  "mypy",
  "pytest",
  "pytest-cov",
  "testcontainers[postgres]",
]

[tool.ruff]
src = ["src", "tests"]

[tool.mypy]
python_version = "3.14"
strict = true
packages = ["example_service"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra --strict-markers"
```

`uv.lock` pins mypy, pytest, and testcontainers. CI runs `uv sync --frozen` in the test jobs, so a floating upgrade fails the job until the lockfile is committed. The `lint` job does not repeat these flags. It runs pre-commit, and the Ruff hook brings its own Ruff at `v0.17.8`.

When the template adds a Ruff rule, it adds it in the template's `pyproject.toml` so every region gets the same file. The starting point is Ruff's default selection.

## `.gitignore`

Copy [Python.gitignore](https://github.com/github/gitignore/blob/main/Python.gitignore) from github/gitignore unchanged. It already ignores `.env`, virtualenvs, caches, and build output. Append only the names it does not cover:

```gitignore
.env.*
!.env.example
*.pem
*.key
credentials.json
secrets/
```

Commit `.python-version` and `uv.lock`. The upstream template leaves both commented, with a note that applications should commit the lockfile. Keep that comment, and commit the files.

## `.editorconfig`

[EditorConfig](https://editorconfig.org/) keeps the editor on the same indent Ruff uses for Python.

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space

[*.py]
indent_size = 4

[*.{yml,yaml,toml,json}]
indent_size = 2
```

## Hooks

Install pre-commit once on the workstation (`uv tool install pre-commit` or `pipx install pre-commit`). In the repository:

```bash
pre-commit install
pre-commit install --hook-type commit-msg
```

`.pre-commit-config.yaml` uses the hook repositories those projects publish. `check-added-large-files` keeps its default of 500 KB. The mypy `rev` is a real tag from [mirrors-mypy](https://github.com/pre-commit/mirrors-mypy/tags), the same mypy release as `uv.lock`. Add libraries mypy must see under `additional_dependencies`, which is that mirror's own field.

```yaml
default_install_hook_types: [pre-commit, commit-msg]
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-toml
      - id: check-json
      - id: check-added-large-files
      - id: check-merge-conflict
      - id: detect-private-key
      - id: check-case-conflict

  - repo: https://github.com/compilerla/conventional-pre-commit
    rev: v4.4.0
    hooks:
      - id: conventional-pre-commit
        stages: [commit-msg]

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.17.8
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: vX.Y.Z
    hooks:
      - id: mypy
        args: [--strict]
```

The first two repositories are the same in Python, TypeScript, and Java. `ruff-check` and `ruff-format` are the hooks from Astral's README.

CI runs `pre-commit run --all-files`. A hook that rewrites a file fails the job, which is the action's check mode. Someone who commits with `--no-verify` still cannot merge. The commit-msg hook runs on the laptop. The all-files run covers the file hooks.

## Commands

| Stage | Command |
| --- | --- |
| lint | `pre-commit run --all-files` |
| unit | `uv sync --frozen`, then `uv run pytest tests --ignore=tests/integration` |
| integration | `uv run pytest tests/integration` |

An integration test lives in `tests/integration/` and uses Testcontainers. The marker is pytest's own marker mechanism, so the nightly job can select slow tests later.

```python
import pytest
from testcontainers.postgres import PostgresContainer

pytestmark = pytest.mark.integration

def test_round_trip():
    with PostgresContainer("postgres:16") as postgres:
        url = postgres.get_connection_url()
        assert url
```

The integration job needs a Docker daemon. The unit job does not. The workflow files are in [CI and integration tests](cicd-integration-tests.md). On GitHub the lint job is `pre-commit/action@v3.0.1`. On GitLab it is `pip install pre-commit` and `pre-commit run --all-files`.

## New repository

```bash
uv python pin 3.14
uv init --package example-service
uv add --dev "ruff==0.17.8" mypy pytest pytest-cov "testcontainers[postgres]"
uv lock
pre-commit install
pre-commit install --hook-type commit-msg
pre-commit run --all-files
```

Replace the mypy hook `rev` with the `v` tag that matches the mypy version in `uv.lock` before that run. Copy Python.gitignore, append the secret lines, and add EditorConfig before the first push. Add a root `AGENTS.md` as in [AGENTS.md](agents.md), with the commands from this page. Create `develop` from `master` and run `git flow init` as in [Git branching](git-branching.md).

An existing repository moves to `strict` mypy one package at a time. A package that is already strict stays strict.

Ruff `0.17.8` and pre-commit-hooks `v6.0.0` are the releases checked for this proposal on 25 December 2026. conventional-pre-commit is pinned to the git tag `v4.4.0`. The platform template bumps a hook `rev` with `pre-commit autoupdate`, then rolls that file out.
