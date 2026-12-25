# TypeScript and JavaScript

New front-end and Node repositories use TypeScript on Node.js 26 LTS, [pnpm](https://pnpm.io/), and [Biome](https://biomejs.dev/). Biome is the formatter and the linter. Its formatter settings are [Prettier's published defaults](https://prettier.io/docs/options). The CI command is Biome's own `biome ci`.

JavaScript files in an existing repository use the same Biome config and the same hook. New modules are TypeScript.

![Where TypeScript sits in the shared gate](images/language-gates.png)

| | |
| --- | --- |
| Runtime | Node.js 26 LTS, in `.nvmrc` and `engines` |
| Packages | pnpm. One lockfile: `pnpm-lock.yaml` |
| Format and lint | Biome `2.6.12`, command `biome ci` |
| Layout | Prettier's defaults: line width 80, indent width 2, spaces, double quotes, semicolons, trailing commas `all` |
| Types | `tsc --noEmit` with `strict` |
| Tests | Vitest. Integration files end in `.integration.test.ts` |
| Hook | [pre-commit](https://pre-commit.com) 4 or newer |

`indentStyle` is `space` so the file matches Prettier. Biome's own default indent is a tab. Line width 80, indent width 2, double quotes, semicolons, and trailing commas `all` are the published defaults of both tools.

An existing Node 22 or Node 24 repository may stay there while that line is still in maintenance. It uses this Biome config and these job names. A new repository starts on Node 26.

## Repository layout

```text
package.json
pnpm-lock.yaml
.nvmrc                      # contains: 26
biome.json
tsconfig.json
.gitignore                  # github/gitignore Node.gitignore, plus the secret lines it lacks
.editorconfig
.pre-commit-config.yaml
src/
  export.ts
  export.test.ts
  export.integration.test.ts
```

## `package.json`

Pin TypeScript and Vitest to exact current versions (`pnpm add -D -E`). Biome is pinned here because this proposal checked `2.6.12`.

```json
{
  "name": "example-service",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=26 <27"
  },
  "scripts": {
    "lint": "biome ci",
    "typecheck": "tsc --noEmit",
    "test": "vitest run --exclude \"**/*.integration.test.ts\"",
    "test:integration": "vitest run \"**/*.integration.test.ts\""
  },
  "devDependencies": {
    "@biomejs/biome": "2.6.12"
  }
}
```

Set `packageManager` to the exact pnpm version the repository installs (`pnpm --version`), and enable Corepack. CI installs with `pnpm install --frozen-lockfile`.

If `package-lock.json` or `yarn.lock` is present, `lint` fails. One repository, one package manager.

## `biome.json`

Run `biome init`, then set the formatter to Prettier's defaults. `linter.rules.preset` is `"recommended"`. `vcs.defaultBranch` is `develop`, matching the Git standard.

```json
{
  "$schema": "https://biomejs.dev/schemas/2.6.12/schema.json",
  "vcs": {
    "enabled": true,
    "clientKind": "git",
    "useIgnoreFile": true,
    "defaultBranch": "develop"
  },
  "files": {
    "ignoreUnknown": true,
    "includes": ["**", "!!**/dist", "!!**/coverage", "!!pnpm-lock.yaml"]
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 80,
    "lineEnding": "lf"
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "double",
      "semicolons": "always",
      "trailingCommas": "all"
    }
  },
  "linter": {
    "enabled": true,
    "rules": {
      "preset": "recommended"
    }
  },
  "assist": {
    "enabled": true,
    "actions": {
      "source": {
        "organizeImports": "on"
      }
    }
  }
}
```

The schema URL tracks the installed Biome version. `files.includes` uses Biome's `!!` force-ignore.

## `tsconfig.json`

`strict` is the TypeScript compiler's own strict mode. The extra flags below are the ones TypeScript documents as strictness that `strict` does not yet include.

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": true,
    "verbatimModuleSyntax": true,
    "target": "ES2024",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "noEmit": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["src"]
}
```

An existing repository that cannot turn on the whole file yet adopts `strict` and `noUncheckedIndexedAccess` first, and does not turn either of them off in a project that already has them.

## `.gitignore`

Copy [Node.gitignore](https://github.com/github/gitignore/blob/main/Node.gitignore) from github/gitignore unchanged. It already ignores `node_modules/`, build output, logs, `.env`, `.env.*`, and keeps `!.env.example`. Append only the names it does not cover:

```gitignore
*.pem
*.key
credentials.json
secrets/
```

Commit `pnpm-lock.yaml`.

## `.editorconfig`

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2
```

The editor's Biome extension formats on save.

## Hooks

```bash
pre-commit install
pre-commit install --hook-type commit-msg
```

The shared repositories match the [Python page](python.md). Biome and `tsc` are local hooks because this proposal does not pin an unverified `biomejs/pre-commit` tag. The Biome command is `biome ci`, the check command from Biome's CI docs. `pass_filenames: false` lets Biome apply `biome.json` itself.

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

  - repo: local
    hooks:
      - id: biome-check
        name: biome check
        entry: pnpm exec biome ci
        language: system
        pass_filenames: false
      - id: tsc
        name: tsc
        entry: pnpm exec tsc --noEmit
        language: system
        pass_filenames: false
```

`biome ci` checks formatting and lint. A skipped hook still fails the merge, because CI runs the same file.

The lint job installs Node, enables Corepack, and runs `pnpm install --frozen-lockfile` before pre-commit, so `pnpm exec` is on `PATH`.

## Commands

| Stage | Command |
| --- | --- |
| lint | `pnpm install --frozen-lockfile`, then `pre-commit run --all-files` |
| unit | `pnpm exec vitest run --exclude '**/*.integration.test.ts'` |
| integration | `pnpm exec vitest run '**/*.integration.test.ts'` |

An integration test uses a real dependency and the `.integration.test.ts` suffix. `@testcontainers/postgresql` is the usual way to start Postgres for a Node test. The integration job provides Docker. The unit job does not.

The workflow shape is in [CI and integration tests](cicd-integration-tests.md). The job names stay `lint`, `unit`, `integration`, and `package`.

## New repository

```bash
pnpm init
pnpm add -D -E @biomejs/biome@2.6.12 typescript vitest
pnpm exec biome init
printf '26\n' > .nvmrc
```

Set the `biome.json` formatter to the Prettier defaults on this page. Add `tsconfig.json`, Node.gitignore plus the secret lines, and the hook file, then install the hooks. Set `packageManager` from `pnpm --version`. Add a root `AGENTS.md` as in [AGENTS.md](agents.md), with the commands from this page. Create `develop` as in [Git branching](git-branching.md).

Biome `2.6.12` is the release checked for this proposal on 25 December 2026. The platform template bumps it in `package.json` and in the `$schema` URL together.
