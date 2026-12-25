# Code Simplifier, then Code Reviewer

This is an extra step on the feature branch, on top of the normal merge request. The simplifier is the Codex skill already installed for this work. The reviewer is the Codex agent next to it. Run them in that order, after the change works, and then open the merge request. The step does not add a new methodology, and it does not replace branch protection or CI.

![Simplify the change, then review it](images/simplify-review.png)

| Step | What | Where it lives |
| --- | --- | --- |
| 1 | The change is done and the unit tests pass | The feature branch |
| 2 | Code Simplifier, when its own triggers apply | `~/.codex/skills/code-simplifier/SKILL.md` |
| 3 | Code Reviewer | `~/.codex/agents/code-reviewer.toml` |
| 4 | A human reviews the merge request | GitHub or GitLab |

There is no separate code-simplifier agent file. The skill's display name is Code Simplifier. Its prompt file says to invoke it as:

```text
Use $code-simplifier to simplify a specific code path without changing behavior.
```

Point that prompt at the diff for the ticket, not at the whole repository.

## When to run it

The skill's own triggers are the rule:

- a long function with more than one responsibility
- deep nesting, or a callback or promise chain
- duplicated logic across nearby paths
- a variable, function, or type name that hides what it holds
- a conditional that is hard to follow
- code that is hard to test because responsibilities are mixed

When the code is already reasonably clear, the skill says so and stops. Record that sentence in the merge request. The reviewer still runs. A human still approves.

The skill is for code that already works. Feature design, bug forensics, and a findings-first review stay outside it. The reviewer covers the last of those.

## What the simplifier changes

The skill is a behavior-preserving refactor of code that already works and is harder to read than it should be.

It may:

- split a long function into a small, named helper
- replace deep nesting with a guard clause
- remove duplication when the shared shape is real
- rename a variable, function, or type that hides what it holds
- make a conditional readable

It keeps the public API, the data shapes, the error handling, and the side effects. It reads the surrounding code first and follows the local style.

It stops when the only way to make the code clear is a new design. It says so, and it separates that recommendation from the small cleanup. It does not start the redesign inside the same change.

After it edits, run the unit tests again. They should pass for the same reasons they passed before.

## What the reviewer looks for

The agent in `~/.codex/agents/code-reviewer.toml` reviews the diff the simplifier left behind. It leads with findings. Each finding has a severity, a file, the problem, why it matters, and the change it recommends.

Its order is:

1. Correctness and behavior regressions
2. Data loss, corruption, and races
3. Error handling
4. API and migration risk
5. Security and privacy
6. Performance that would show up in real use
7. Missing tests for the changed behavior
8. Readability that will cost the next change

Fix the findings, re-run the tests, and only then open the merge request into `develop`. The agent does not approve the merge. Branch protection still requires a human approval. See [Git branching](git-branching.md).

## Where this sits in the delivery path

```text
feature branch
  implement
  unit tests pass
  Code Simplifier          ~/.codex/skills/code-simplifier
  unit tests still pass
  Code Reviewer            ~/.codex/agents/code-reviewer.toml
  open the merge request
  CI: lint, unit, integration
  human approval
  merge commit into develop
```

The simplifier runs before CI as well as before the human, so the pipeline reviews the code the team will keep. A simplification that needs a product decision waits, and the merge request says what was left and why.

## Prompt the author can paste

Simplifier:

```text
Use $code-simplifier to simplify the code in this diff without changing behavior.
Stay inside the files touched for <ticket>. Keep the public API, error handling, and side effects.
If the code is already clear, say so and stop.
```

Reviewer, after the tests pass again:

```text
Use the code-reviewer agent on the current diff.
Review only the files changed for <ticket>.
Lead with findings. Include severity, file, why it matters, and the recommended change.
```

Record in the merge request: simplifier ran (or the skill said the code was already clear), tests re-run, reviewer findings fixed or explicitly left with a reason.
