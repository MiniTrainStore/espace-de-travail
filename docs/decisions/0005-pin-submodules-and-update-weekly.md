# 0005. Pin each submodule to a commit and propose updates weekly

- Status: Accepted
- Date: 2026-11-17

## Context

The workspace must describe a known state of the three components, without falling far behind them.

## Decision

The workspace pins each submodule to a commit. Its author moves the pointer after a push in a component (`chore: update the submodules` or a message with the component as scope). Dependabot also opens one grouped update every Monday.

## Rejected options

- Pointers moved only by hand: Dependabot makes sure the workspace follows the components.

## Consequences

- A clone gives a reproducible state.
- The history of this repository contains many pointer commits.
- A pointer can lag until the next update.
- Dependabot proposes its update as a pull request, an exception to [0006](0006-commit-directly-on-main.md).

## References

- [`dependabot.yml`](../../.github/dependabot.yml), [`AGENTS.md`](../../AGENTS.md)
- Commit `2146a11`
