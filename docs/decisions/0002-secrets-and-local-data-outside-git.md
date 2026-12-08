# 0002. Keep secrets, customer data and local data out of Git

- Status: Accepted
- Date: 2026-11-08

## Context

The former scripts of this public repository used an API key and a browser profile. When their ignore file went away, these files were one `git add` away from publication.

## Decision

No repository commits secrets or customer data. The local data of the former scripts stays in `.local/`, which Git ignores.

## Rejected options

- Rely on care at commit time: an ignore rule prevents the mistake.

## Consequences

- Each machine holds its own secrets. Git does not back them up.
- Test data in the repositories must be fictitious.

## References

- [`.gitignore`](../../.gitignore), [`AGENTS.md`](../../AGENTS.md)
- Commits `a8ab0f0`, `7059ae5`
