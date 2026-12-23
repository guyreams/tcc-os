# ADR-0001: Record architecture decisions

| | |
|---|---|
| Status | Accepted |
| Date | 2026-12-23 |
| Backlog | [TCC-005](https://github.com/guyreams/tcc-os/issues/5) |
| Requirements | `NFR-OPS-04` |
| Reviewed by | Repository owner |

## Context

TCC-OS is built by part-time volunteers, who will come and go over the life of the system (`G5`). Decisions made on a call, in a chat, or deep in a pull request thread are hard to find later, and a new contributor can't tell whether a choice was deliberate or an accident. `NFR-OPS-04` requires significant technical decisions to be recorded in `docs/adr/`.

Several decisions are due now. The R0 backlog has an ADR item for each foundation choice (TCC-010 to TCC-017), and some decisions the club has already made, such as using Stripe for payments (TCC-015), need their reasons written down.

## Decision

We record significant technical decisions as architecture decision records: short Markdown files in `docs/adr/`, one decision each, following [`0000-template.md`](0000-template.md). The [README](README.md) in that folder says when to write one and how it is reviewed, and lists every ADR with its status.

- ADRs are numbered in the order they are written. Numbers are never changed or reused.
- An ADR starts as **Proposed** in a pull request and becomes **Accepted** after review by at least one other contributor.
- Each ADR compares at least two options against maintainability by volunteers (`G5`), security, monthly cost (`NFR-COST-02`), and portability (`NFR-OPS-10`), and includes a spike or prototype where the choice is uncertain.
- An accepted ADR isn't rewritten. A changed decision gets a new ADR, and the old one is marked **Superseded**.
- The repository is public, so ADRs contain no secrets, club finances, or personal information (`NFR-SEC-03`).

## Alternatives considered

| Option | Volunteer maintenance (`G5`) | Security | Monthly cost (`NFR-COST-02`) | Portability (`NFR-OPS-10`) |
|---|---|---|---|---|
| ADRs in the repository (chosen) | Plain Markdown next to the code, reviewed in the same pull requests | Reviewed like code. Public, so nothing sensitive goes in | Free | Plain text that moves with the repository |
| GitHub wiki | Easy to edit, but changes aren't reviewed and drift from the code | Edits aren't reviewed | Free | A separate repository that is easy to lose track of |
| Issues and pull request threads only | Nothing extra to write | Same as the repository | Free | Tied to GitHub. Scattered and hard to search |
| Shared documents outside GitHub | Familiar to board members | Access managed outside GitHub | Free | Outside the repository, and new contributors may not have access |

A wiki or shared documents separate the reasons from the code they explain, and nothing makes them get reviewed. Issues and pull requests are where decisions get discussed, and an ADR links to them, but a long thread rarely says clearly what was decided in the end.

## Consequences

- Each "ADR:" item in the backlog produces a file in `docs/adr/`. The item is done when its ADR is accepted.
- Writing an ADR takes an hour or two. In return, nobody has to rediscover the reasons later.
- Decisions the club has already made, such as Stripe, get ADRs that record their reasons after the fact.
- Reviewers can question a decision before code depends on it.
- [Requirements §8.2](../REQUIREMENTS.md#82-proposals-to-be-confirmed-by-adr) lists proposals to be confirmed by ADR. As each ADR is accepted, §8.2 should link to it.

## References

- Michael Nygard, [Documenting architecture decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions), 2011.
