# 0003. Never use the em dash

- Status: Accepted
- Date: 2026-11-16

## Context

The texts of the business card, the documentation and the shop need one typography rule.

## Decision

Never use the em dash (the long dash) in any text of any repository: print, interface, documentation. Use a comma, a colon or a different sentence.

## Rejected options

- The em dash as a separator, as in the first card titles and texts: the owner does not want it. No further reason is documented.

## Consequences

- Every text needs this check, including generated exports and translations.

## References

- [`AGENTS.md`](../../AGENTS.md)
- Commits `6749988`, `7059ae5`
