# Architecture decision records

An architecture decision record (ADR) is a short file that records one decision: the context, the decision, the rejected options and the consequences. This folder records only the decisions that span several repositories of Mini Train Store. Each repository records its own decisions in its `docs/decisions/` folder: [boutique](https://github.com/MiniTrainStore/boutique) (private), [identite](https://github.com/MiniTrainStore/identite/tree/main/docs/decisions) and [extension](https://github.com/MiniTrainStore/extension/tree/main/docs/decisions). To add one, copy [the template](modele.md) to `NNNN-short-title.md` with the next number, fill in every section and add a row to the table. The status is "Accepted", "Superseded by NNNN" or "Deprecated". Do not rewrite a past decision: when it changes, write a new record and change only the status of the old one.

| No. | Decision | Status | Date |
| --- | --- | --- | --- |
| [0001](0001-private-repository-for-the-shop.md) | Keep the shop in a private repository | Accepted | 2026-11-08 |
| [0002](0002-secrets-and-local-data-outside-git.md) | Keep secrets, customer data and local data out of Git | Accepted | 2026-11-08 |
| [0003](0003-no-em-dash.md) | Never use the em dash | Accepted | 2026-11-16 |
| [0004](0004-one-repository-per-component.md) | Give each component its own repository, gathered as submodules | Accepted | 2026-11-17 |
| [0005](0005-pin-submodules-and-update-weekly.md) | Pin each submodule to a commit and propose updates weekly | Accepted | 2026-11-17 |
| [0006](0006-commit-directly-on-main.md) | Commit directly on main | Accepted | 2026-11-17 |
| [0007](0007-french-for-the-customer.md) | Write the content for the user in French | Accepted | 2026-11-17 |
