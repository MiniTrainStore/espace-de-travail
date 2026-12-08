# 0007. Write the content for the user in French

- Status: Accepted
- Date: 2026-11-17

## Context

Mini Train Store is a French shop. Many of its customers are older model railway enthusiasts. Readability and plain wording matter more than visual effects.

## Decision

Write all content for the user (shop, cards, extension interface) in French, with correct accents and plain labels. Commit messages are in English.

## Rejected options

- English for the interface: the customers and the seller read French.

## Consequences

- Technical documentation can be in French or English, following each repository.
- The shop later adds translations. French stays the language in which content is written first. See `docs/conception/14-traduction.md` in the private [boutique](https://github.com/MiniTrainStore/boutique) repository.

## References

- [`AGENTS.md`](../../AGENTS.md)
- Commit `7059ae5`
