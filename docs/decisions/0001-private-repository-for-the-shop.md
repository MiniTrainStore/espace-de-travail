# 0001. Keep the shop in a private repository

- Status: Accepted
- Date: 2026-11-08

## Context

A new online shop replaces the Odoo shop. Its code comes with configuration and business rules. This repository, which holds the other assets, is public.

## Decision

Put the shop in its own private repository, `boutique`, and link it here as a submodule.

## Rejected options

- The shop in this public repository: the configuration and business rules of the shop stay private.

## Consequences

- The public repositories stay free of business data.
- Cloning `boutique/` needs access to the private repository.
- A document in a public repository must not copy private content of the shop. A link to it is readable only with access.

## References

- [`.gitmodules`](../../.gitmodules)
- Shop design: `docs/conception/README.md` in [boutique](https://github.com/MiniTrainStore/boutique)
- Commits `d4dcb27`, `96bfa9c`
