# Architecture decision records

An architecture decision record (ADR) is a short document about one significant technical decision: the situation, what we chose, what else we considered, and what follows from it. ADRs let a volunteer who joins next year see why TCC-OS is built the way it is, without having to find someone who was there. [ADR-0001](0001-record-architecture-decisions.md) records why we keep them.

## When to write one

Write an ADR when a decision:

- Is expensive to reverse, such as a framework, the database, the hosting setup, or an outside service that holds club data or money.
- Changes how contributors work, such as tooling, repository layout, testing, or deployment.
- Affects security, privacy, cost, or the club's legal obligations.
- Chooses between options that reasonable contributors could disagree about.

Choices that are easy to change later, such as a small library inside one module, don't need one. If you're not sure, ask on the issue.

The decisions we already know we need are the "ADR:" items in the [backlog](../BACKLOG.md), most of them in epic E1.

## How to write one

1. Copy [`0000-template.md`](0000-template.md) to `NNNN-short-title.md`, using the next free number. Numbers are permanent and never reused.
2. Fill in every section. Compare at least two options against what matters most to us: maintainability by part-time volunteers (`G5`), security, monthly cost (`NFR-COST-02`), and portability (`NFR-OPS-10`).
3. Where the choice is uncertain, try it first with a small spike or prototype, and link to it.
4. Open a pull request with the status **Proposed** that references the backlog item, and add a row to the index below.
5. At least one other contributor reviews it. Once it's agreed, change the status to **Accepted**, in the ADR and in the index, and merge.

This repository is public. ADRs never contain secrets, keys, club finances, or personal information.

## Statuses

| Status | Meaning |
|---|---|
| Proposed | Under review. Not yet the decision. |
| Accepted | The decision. Code and documents follow it. |
| Rejected | Considered and not adopted. Kept for the record. |
| Superseded by ADR-NNNN | Replaced by a later decision. |
| Deprecated | No longer applies, and nothing replaces it. |

Don't rewrite an accepted ADR. To change a decision, write a new ADR that supersedes it, and change the old one's status to point to the new one. Fixing typos and broken links is fine.

## Index

| ADR | Title | Status | Date | Backlog |
|---|---|---|---|---|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted | 2026-12-23 | [TCC-005](https://github.com/guyreams/tcc-os/issues/5) |
| [0002](0002-payment-processor-stripe.md) | Payment processor: Stripe | Accepted | 2026-12-23 | [TCC-015](https://github.com/guyreams/tcc-os/issues/11) |
