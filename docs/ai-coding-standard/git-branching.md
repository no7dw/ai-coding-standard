# Git branching

Every region uses [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/) by Vincent Driessen, and creates the branches with the maintained [git-flow AVH](https://github.com/petervanderdoes/gitflow-avh) CLI. The CLI's default prefixes are the branch names.

In March 2020 he wrote that a team which continuously delivers one version of a web app should pick a simpler flow. We still adopt git-flow. We ship versioned artifacts, and we patch the version that is in production while the next release continues on `develop`. That is the case the model was built for.

![Git branching model by Vincent Driessen, CC BY-SA 4.0](images/git-branching-model.png)

*Vincent Driessen, “A successful Git branching model”, [nvie.com](https://nvie.com/posts/a-successful-git-branching-model/). The diagram is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Keep this attribution with the figure.*

Colors in the chart below match that diagram. The names are the git-flow CLI defaults.

![Five branches and the git-flow names](images/branch-rules.png)

## Install and init

Install the AVH edition from [its repository](https://github.com/petervanderdoes/gitflow-avh). Then, in a new clone:

```bash
git flow init
```

Accept every default except the version tag prefix. Answer that prompt with `v`, so GitHub and GitLab release pages see `vX.Y.Z`.

| Prompt | Answer |
| --- | --- |
| Branch for production releases | `master` |
| Branch for the next release | `develop` |
| Feature branches | `feature/` |
| Release branches | `release/` |
| Hotfix branches | `hotfix/` |
| Support branches | `support/` (leave the default; this standard does not open support branches) |
| Version tag prefix | `v` |

`git flow init -d` accepts the defaults and leaves the tag prefix empty. Use the prompts above so the prefix is `v`.

## Branches

| Branch | Branch off from | Merge back into | Name | Lifetime |
| --- | --- | --- | --- | --- |
| feature | `develop` | `develop` | `feature/<name>` | One change, then delete |
| develop | — | — | `develop` | Stays open |
| release | `develop` | `master` and `develop` | `release/<version>` | Fixes and the version only |
| hotfix | `master` | `master` and `develop` | `hotfix/<version>` | The production fix only |
| master | — | — | `master` | Tagged releases only |

`develop` is created once, from `master`, when the repository is created. After that it stays open. It is the integration line for the next release. Nightly builds come from `develop`.

`master` is production. Each merge into `master` is a release and gets an annotated tag.

If a `release/*` branch is open, merge the hotfix into that release branch and into `master`. The release merge carries the fix to `develop`. Also merge it to `develop` immediately when work on `develop` needs the fix before the release finishes.

## Names

```text
feature/142-export-orders
release/1.4.0
hotfix/1.4.1
```

- The feature name keeps the tracker's own key. The slug is lowercase, words separated by hyphens. `git flow feature start` adds the `feature/` prefix.
- The version is `MAJOR.MINOR.PATCH` ([Semantic Versioning](https://semver.org/)).
- The branch is `release/1.4.0`. The tag is `v1.4.0`. The `v` prefix is the CLI's version tag prefix, on the tag.
- These prefixes are reserved: `master`, `develop`, `release/`, `hotfix/`, `feature/`.

## Starting a branch

`master` and `develop` are protected, so the finish step is a merge request. The host creates the `--no-ff` merge when the request is accepted. `git flow feature finish`, `git flow release finish`, and `git flow hotfix finish` merge on the laptop and will be rejected by that protection.

**Feature.** One ticket. Start it from an up-to-date `develop`.

```bash
git checkout develop
git pull
git flow feature start 142-export-orders
```

That creates `feature/142-export-orders`. Push it and open the merge request into `develop`.

**Release.** Cut when `develop` holds everything intended for that version. The first commit sets the version. After that, only bug fixes, the changelog, and release metadata. The next feature waits on `develop`.

```bash
git checkout develop
git pull
git flow release start 1.4.0
```

That creates `release/1.4.0`. When the release is ready, open two merge requests:

1. `release/1.4.0` into `master`. After it merges, tag the merge commit.
2. `release/1.4.0` into `develop`, so the fixes travel forward.

```bash
git checkout master
git pull
git tag -a v1.4.0 -m "v1.4.0"
git push origin v1.4.0
```

**Hotfix.** Cut from the `master` that is running in production. Bump the patch version first, then commit the fix.

```bash
git checkout master
git pull
git flow hotfix start 1.4.1
```

That creates `hotfix/1.4.1`. Merge into `master`, tag `v1.4.1`, and merge back as described under the chart.

## Merge commits

The original model finishes a feature, release, or hotfix with `git merge --no-ff`. On a protected branch the host creates that commit when the merge request is accepted.

![Merge commit compared with a fast-forward](images/git-merge-no-ff.png)

*Same source and license as the diagram above. The left history is the one this standard keeps: the feature stays visible as a group of commits and can be reverted as one merge.*

Host settings, identical in every region:

| Host | Setting |
| --- | --- |
| GitHub | Allow merge commits. Disable squash merges and rebase merges. |
| GitLab | Merge method: merge commit. Disable fast-forward merge. |

Require a merge request, a passing pipeline, and one approval from someone other than the author. Delete the source branch when a feature, release, or hotfix merges.

On a feature branch, `git pull --rebase` is fine while nobody else is building on those commits. Do not rebase `develop` or `master`.

## What each branch is allowed to contain

**Feature.** The ticket, its tests, and the Code Simplifier pass described in [code-simplify-agent.md](code-simplify-agent.md). Open the merge request into `develop`.

**Release.** The version, bug fixes, the changelog, and release metadata.

**Hotfix.** The production fix and the patch version bump.

## Repository creation

GitHub creates `main`. Rename it before anyone clones the repository, so every region sees `master`.

```bash
git branch -m main master
git push -u origin master
git push origin --delete main
git checkout -b develop master
git push -u origin develop
```

Then set the default branch to `develop`, protect both long-lived branches, and run `git flow init` with the answers in the table above.

| Branch | Protection |
| --- | --- |
| `master` | No direct push, no force push, no deletion. Merge request, one approval, `lint`, `unit`, and `integration` required. |
| `develop` | Same as `master`. |
| `v*` tags | Annotated tags. Created from the `master` merge commit. |

`develop` is the default branch so a new clone, and the scheduled nightly pipeline, start from the next release. Production deploys from `master`, not from the default branch.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/), enforced by [conventional-pre-commit](https://github.com/compilerla/conventional-pre-commit) on the `commit-msg` hook. The hook's default types are the allowed types. The subject is imperative, the type is lowercase, and there is no trailing period. Git's own guidance is to keep the subject within 72 characters.

```text
feat: add order export
fix: close the file when the retry fails
refactor: split the pricing loop
test: cover the empty export
```

A breaking change uses `feat!:` or `fix!:` and a `BREAKING CHANGE:` footer, as the spec describes. The merge request title uses the same subject line.

The hook is installed from the language page with `pre-commit install --hook-type commit-msg`.

## Day to day

```text
develop ── feature/<name> ── merge commit ── develop
develop ── release/<version> ── merge commit ── master (tag vX.Y.Z)
                                  └── merge commit ── develop
master  ── hotfix/<version>  ── merge commit ── master (tag vX.Y.Z)
                                  └── merge commit ── develop
                                     (or into the open release branch)
```

Push the feature branch and open the merge request. The hook and CI rules are in the language pages and in [CI](cicd-integration-tests.md).
