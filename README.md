# TCC-OS: Temecula Chess Club Operating System

TCC-OS is the system the Temecula Chess Club, a volunteer-run non-profit, will use to run the club: members and families, dues, club nights and check-in, events and tournaments, volunteers, donations, and communications.

> **Status: planning.** There's no application code yet. We're agreeing on requirements and the first milestones, so feedback on the documents below is the most useful contribution right now.

## Documents

| Document | What's in it |
|---|---|
| [Requirements](docs/REQUIREMENTS.md) | Goals, users and roles, functional and non-functional requirements, proposed architecture, open questions |
| [Backlog](docs/BACKLOG.md) | Releases, epics, and work items, with acceptance criteria for the first ones |
| [Project board](https://github.com/users/guyreams/projects/1) | Status, priority, and size of every work item, one [issue](https://github.com/guyreams/tcc-os/issues) each |
| [Contributing](CONTRIBUTING.md) | How to help, and the rules for working in a public repository |

## What it will do

- **Membership**: people, households, and guardians; membership types; online join and renewal; waivers and consents.
- **Payments**: dues, event fees, and donations through a hosted payment processor, with emailed receipts.
- **Club nights and events**: calendar, recurring events, check-in on a phone or tablet, attendance history, online registration.
- **Tournaments**: online entries with eligibility checks, export to pairing software, published results.
- **Volunteers**: roles, shifts, and youth-protection clearance tracking.
- **Donations and finance**: donor acknowledgments, giving statements, and reports for the board, the Treasurer, and grants.
- **Classes**: scholastic programs, coach rosters, and student progress.

## Technology direction

- TypeScript on Node.js.
- Packaged as containers and hosted on Google Cloud. Cloud Run and Cloud SQL for PostgreSQL are proposed.
- GitHub Actions for CI/CD.

Framework choices are still open and will be made through Architecture Decision Records. See [Requirements §8](docs/REQUIREMENTS.md#8-technical-constraints-and-proposed-architecture) and the R0 items in the [Backlog](docs/BACKLOG.md#r0-foundations).

## Getting involved

1. Read the [requirements](docs/REQUIREMENTS.md) and open an issue for anything missing, wrong, or unclear.
2. If you know how the club runs today, help answer the [open questions](docs/REQUIREMENTS.md#11-open-questions).
3. Pick up an R0 item from the [backlog](docs/BACKLOG.md#ready-to-start-r0-details).

This repository is public. **Never commit or post real member information, secrets, or screenshots that show personal data.** See [Contributing](CONTRIBUTING.md) for details.

## License

[MIT](LICENSE).
