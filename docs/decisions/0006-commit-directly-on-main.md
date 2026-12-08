# 0006. Commit directly on main

- Status: Accepted
- Date: 2026-11-17

## Context

The project has one maintainer. Each change must reach the `main` branch quickly.

## Decision

In the workspace and its three components, commit directly on `main` and push after each finished piece of work. Messages follow Conventional Commits, in English.

## Rejected options

- A branch and a pull request for each change: the maintainer does not need them.

## Consequences

- No pull request step delays a change.
- No review gate exists on the server side.

## References

- [`AGENTS.md`](../../AGENTS.md)
- Commit `7059ae5`
