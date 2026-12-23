# Contributing to TCC-OS

Thanks for helping the Temecula Chess Club. Everyone here is a volunteer, so clear writing and small, focused changes go a long way.

## Where the project is

We're in the planning phase. The most useful things to do now:

1. **Review the [requirements](docs/REQUIREMENTS.md).** Open an issue, or a pull request, for anything missing, wrong, or unclear.
2. **Answer [open questions](docs/REQUIREMENTS.md#11-open-questions)** if you know how the club works today.
3. **Take an R0 item** from the [backlog](docs/BACKLOG.md#ready-to-start-r0-details): project setup and architecture decisions. Comment on its issue, or ask a maintainer, before starting, so two people don't do the same work.

## Rules for a public repository

Everything here is visible to anyone on the internet: code, issues, pull requests, commit messages, and screenshots.

- **No real personal data.** Never commit or post real information about members, families, donors, or volunteers, and especially not about minors. Use synthetic data; the seed script (TCC-021) will generate it.
- **No secrets.** Never commit API keys, passwords, service account keys, or `.env` files. If you commit one by accident, tell a maintainer right away so it can be revoked. Deleting the commit isn't enough.
- **No internal club information.** Keep club finances, background-check information, and board matters out of this repository.
- **Report security problems privately.** Use GitHub's private vulnerability reporting (enabled by TCC-003), not a public issue.

## Working on a change

- Create a branch from `main` and keep each pull request to one item or topic.
- Reference the backlog ID (`TCC-###`) or issue number in the pull request.
- Write commit messages with a short summary line in the imperative, such as "Add membership type model".
- Pull requests need a review and passing checks before merging, once CI is in place (TCC-023).

## Changing the requirements

- Edit [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) in a pull request and explain why.
- Requirement IDs are permanent. Don't renumber or reuse them. Mark a requirement that's no longer wanted as *Withdrawn*, with a reason.
- Add a line to the document history at the end of the file.
- Record significant technical decisions as ADRs in [`docs/adr/`](docs/adr/README.md), which explains when to write one and how they're reviewed.

## Code of conduct

A formal code of conduct is coming (TCC-002). Until then: be kind, assume good intent, and remember that everyone here is giving their own time.
