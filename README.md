# TCC-OS: Temecula Chess Club Operating System

TCC-OS is the system the Temecula Chess Club, a volunteer-run non-profit, will use to run the club: members and their profiles, memberships, the club schedule and check-in, tournaments, courses, messaging, and the public website, all managed by club staff from one admin area.

> **Status: planning.** There's no application code yet. We're agreeing on requirements and the first milestones, so feedback on the documents below is the most useful contribution right now.

## Documents

| Document | What's in it |
|---|---|
| [Requirements](docs/REQUIREMENTS.md) | Goals, users and roles, functional and non-functional requirements, proposed architecture, open questions |
| [Backlog](docs/BACKLOG.md) | Releases, epics, and work items, with acceptance criteria for the first ones |
| [Design brief](docs/DESIGN-BRIEF.md) | The screens, flows, and design rules, for designers making mockups |
| [Workflows](docs/WORKFLOWS.md) | Screen-by-screen flows for families, players, and staff, for the team to mark up |
| [Architecture decisions](docs/adr/README.md) | Technical decisions and the reasons for them, starting with Stripe for payments |
| [Project board](https://github.com/users/guyreams/projects/1) | Status, priority, and size of every work item, one [issue](https://github.com/guyreams/tcc-os/issues) each |
| [Contributing](CONTRIBUTING.md) | How to help, and the rules for working in a public repository |

## What it will do

In release order:

- **Members and memberships** (R1): profiles, households and guardians, membership types, online join and renewal, waivers and consents, payments with emailed receipts.
- **Club schedule and check-in** (R1): the club calendar, recurring events, and check-in on a phone or tablet.
- **Classes** (R1): online class sign-up and payment. A first visit is free: open play or a first lesson, with no account needed.
- **Website** (R1): a new public site replacing the Square site at www.temeculachess.com, with pages volunteers edit themselves, articles (announcements, event results, why chess, club news), and a link to review the club on Google.
- **Admin area** (R1): one place for staff to manage everything, with access based on their roles.
- **Tournaments** (R2): registration and entry fees, postings, pairings, and results, connected to CaissaChess (the TDs' tournament software) and US Chess.
- **Games, ratings, and Kibitz** (R2b): members' linked chess accounts, a club game database and leaderboard, and game files for Kibitz.
- **Courses** (R3): check-in and rosters for each session, sibling discounts, and refunds.
- **Messaging and content** (R4): email and text messages to members and groups, feedback surveys, testimonials, photo albums, and scheduled and members-only articles.
- **Donations, volunteers, and operations** (R5): donations and acknowledgments, finance reports, volunteer shifts, equipment, and club documents.

## Technology direction

- TypeScript on Node.js.
- Packaged as containers and hosted on Google Cloud. Cloud Run and Cloud SQL for PostgreSQL are proposed.
- GitHub Actions for CI/CD.

Framework choices are still open and will be made through [Architecture Decision Records](docs/adr/README.md). See [Requirements §8](docs/REQUIREMENTS.md#8-technical-constraints-and-proposed-architecture) and the R0 items in the [Backlog](docs/BACKLOG.md#r0-foundations).

## Getting involved

1. Read the [requirements](docs/REQUIREMENTS.md) and open an issue for anything missing, wrong, or unclear.
2. If you know how the club runs today, help answer the [open questions](docs/REQUIREMENTS.md#11-open-questions).
3. Pick up an R0 item from the [backlog](docs/BACKLOG.md#ready-to-start-r0-details).

This repository is public. **Never commit or post real member information, secrets, or screenshots that show personal data.** See [Contributing](CONTRIBUTING.md) for details.

## License

[MIT](LICENSE).
