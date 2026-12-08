# 0004. Give each component its own repository, gathered as submodules

- Status: Accepted
- Date: 2026-11-17

## Context

One public repository held the visual identity and the browser extension, next to a submodule for the shop. The three components have different content, tools and visibility.

## Decision

Use the GitHub organization MiniTrainStore with one repository per component: `boutique` (private), `identite` and `extension` (public). This repository, `espace-de-travail`, becomes a workspace: it gathers them as Git submodules and holds no code. The assets and the extension moved with their history.

## Rejected options

- Keep the assets and the extension in one repository: reason not documented.

## Consequences

- Each component is built, tested and released on its own, with its own `AGENTS.md`.
- A change goes to the component repository first. The workspace then records the new commit.
- A change that spans components needs several commits and pushes.
- Commit hashes in a component repository differ from the hashes of the same changes in the history of this repository.

## References

- [`README.md`](../../README.md), [`.gitmodules`](../../.gitmodules)
- Commits `43fc0a7`, `e93fc9c`
