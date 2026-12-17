# TCC-OS Backlog

The work needed to deliver the [requirements](REQUIREMENTS.md), grouped into releases and epics. Every item is a [GitHub issue](https://github.com/guyreams/tcc-os/issues), and the [project board](https://github.com/users/guyreams/projects/1) tracks status, priority, and size.

This file is the roadmap. The issues are the source of truth for details, discussion, and status, and the board for current priority and size; the values below are the initial plan. To add an item, open an issue with the next free `TCC-###` ID in its title, add it to the board, and add a row here.

Last updated: 2026-12-16

## How to read this backlog

- **ID**: `TCC-###`, linked to its issue. Permanent; never reused. Each release is a GitHub milestone, and each epic is an `epic:` label.
- **Priority** is relative to the release the item is in:
  - **P0**: the release can't ship without it.
  - **P1**: should be in the release.
  - **P2**: nice to have in the release.
  - **P3**: opportunistic; may move to a later release.
- **Size** is a rough guess at focused effort for one developer:
  - **S**: up to a day.
  - **M**: 2–4 days.
  - **L**: 1–2 weeks.
  - Anything bigger gets split before work starts.
- **Reqs** link items to requirement IDs. **Depends** lists items or [open questions](REQUIREMENTS.md#11-open-questions) (`Q#`) that must be resolved first.
- Items marked `good first issue` are suitable for someone new to the project.

## Releases

The board may reorder releases after R1.

| Release | Goal | Done when |
|---|---|---|
| **R0: Foundations** | A secure, deployable skeleton | A user can sign in to the staging app, roles are enforced, the audit log records changes, and every merge to `main` deploys to staging automatically. |
| **R1: Membership MVP** | Retire the membership spreadsheets | Existing members are imported; people join, pay, and renew online; volunteers check people in at club night; the board can see who is current. |
| **R2: Events and communications** | Online event registration and announcements | Members register and pay for events with waitlists; admins email segments of the membership. |
| **R3: Tournaments and volunteers** | Tournament entries and volunteer compliance | Players enter tournaments online, TDs export entrants to pairing software and publish results, and volunteer clearances are tracked. |
| **R4: Donations and finance** | Fundraising and the Treasurer's reporting | Online donations with compliant acknowledgments; income reports and accounting export. |
| **R5: Programs and operations** | Classes, scholastic programs, and club assets | Guardians enroll children in classes, coaches take attendance, equipment is tracked. |

---

## R0: Foundations

### E0: Project setup

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-001](https://github.com/guyreams/tcc-os/issues/1) | Choose an open-source license and add `LICENSE` | P0 | S | — | Q16 |
| [TCC-002](https://github.com/guyreams/tcc-os/issues/2) | Add `CODE_OF_CONDUCT.md`, `SECURITY.md`, and issue and pull request templates `good first issue` | P0 | S | — | — |
| [TCC-003](https://github.com/guyreams/tcc-os/issues/3) | Configure the repository: branch protection, Dependabot, secret scanning with push protection, CodeQL, private vulnerability reporting | P0 | S | NFR-SEC-06 | — |
| [TCC-004](https://github.com/guyreams/tcc-os/issues/4) | Set up labels and a GitHub Project board; move this backlog into issues | P1 | S | — | — |
| [TCC-005](https://github.com/guyreams/tcc-os/issues/5) | Set up ADRs: template, index, and ADR-0001 | P0 | S | NFR-OPS-04 | — |

### E1: Architecture decisions

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-010](https://github.com/guyreams/tcc-os/issues/6) | ADR: monorepo tooling and layout | P0 | S | NFR-OPS-01 | TCC-005 |
| [TCC-011](https://github.com/guyreams/tcc-os/issues/7) | ADR: API framework and API style | P0 | S | NFR-OPS-01 | TCC-005 |
| [TCC-012](https://github.com/guyreams/tcc-os/issues/8) | ADR: web UI framework and component library | P0 | S | NFR-UX-01, NFR-UX-02 | TCC-005 |
| [TCC-013](https://github.com/guyreams/tcc-os/issues/9) | ADR: database access, migrations, and audit capture | P0 | S | NFR-OPS-05, FR-IAM-07 | TCC-005 |
| [TCC-014](https://github.com/guyreams/tcc-os/issues/10) | ADR: authentication, MFA, and guardian-managed accounts | P0 | M | FR-IAM-01, FR-IAM-04, FR-IAM-05 | TCC-005 |
| [TCC-015](https://github.com/guyreams/tcc-os/issues/11) | ADR: payment processor | P1 | S | FR-PAY-01, NFR-SEC-05 | Q3, Q4 |
| [TCC-016](https://github.com/guyreams/tcc-os/issues/12) | ADR: email provider, and build or integrate for newsletters | P1 | S | FR-COM-01, FR-COM-03 | Q10 |
| [TCC-017](https://github.com/guyreams/tcc-os/issues/13) | ADR: hosting topology and monthly cost estimate | P0 | S | NFR-COST-01, NFR-REL-01 | TCC-005, Q11 |

### E2: Engineering foundation

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-020](https://github.com/guyreams/tcc-os/issues/14) | Scaffold the monorepo (`apps/api`, `apps/web`, `packages/shared`) with strict TypeScript, linting, and formatting | P0 | M | NFR-OPS-01 | TCC-010, TCC-011, TCC-012 |
| [TCC-021](https://github.com/guyreams/tcc-os/issues/15) | Local development: Docker Compose with PostgreSQL and a mail catcher; synthetic seed data | P0 | M | NFR-OPS-03, NFR-PRV-06 | TCC-013, TCC-020 |
| [TCC-022](https://github.com/guyreams/tcc-os/issues/16) | Test setup: unit, database integration, and browser end-to-end tests | P0 | M | NFR-OPS-02 | TCC-020 |
| [TCC-023](https://github.com/guyreams/tcc-os/issues/17) | CI on pull requests: lint, type check, test, build image | P0 | S | NFR-OPS-02, NFR-SEC-06 | TCC-022, TCC-024 |
| [TCC-024](https://github.com/guyreams/tcc-os/issues/18) | Production Dockerfile and health endpoint | P0 | S | — | TCC-020 |
| [TCC-025](https://github.com/guyreams/tcc-os/issues/19) | Configuration and secrets: validated environment, `.env.example`, Secret Manager in the cloud | P0 | S | NFR-SEC-03 | TCC-020 |
| [TCC-026](https://github.com/guyreams/tcc-os/issues/20) | Structured logging, request IDs, no personal data in logs, error-handling conventions | P0 | S | NFR-OPS-08, NFR-PRV-07 | TCC-020 |
| [TCC-027](https://github.com/guyreams/tcc-os/issues/21) | Automated accessibility checks of key pages in CI | P1 | S | NFR-UX-01 | TCC-022 |
| [TCC-028](https://github.com/guyreams/tcc-os/issues/22) | Externalize UI strings from the start | P1 | S | NFR-UX-04 | TCC-012 |

### E3: Cloud infrastructure

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-030](https://github.com/guyreams/tcc-os/issues/23) | Create club-owned GCP staging and production projects with budget alerts | P0 | S | NFR-OPS-09, NFR-COST-01 | Q11 |
| [TCC-031](https://github.com/guyreams/tcc-os/issues/24) | Terraform for core infrastructure | P0 | L | NFR-OPS-06, NFR-SEC-04 | TCC-017, TCC-030 |
| [TCC-032](https://github.com/guyreams/tcc-os/issues/25) | Continuous deployment: staging on merge, production with approval | P0 | M | NFR-OPS-07, NFR-SEC-04 | TCC-023, TCC-031 |
| [TCC-033](https://github.com/guyreams/tcc-os/issues/26) | Run database migrations as part of deployment | P0 | S | NFR-OPS-05 | TCC-032 |
| [TCC-034](https://github.com/guyreams/tcc-os/issues/27) | Backups, a restore runbook, and the first restore test | P0 | S | NFR-REL-03 | TCC-031 |
| [TCC-035](https://github.com/guyreams/tcc-os/issues/28) | Monitoring: uptime checks and error alerts to maintainers | P0 | S | NFR-OPS-08, NFR-REL-02 | TCC-032 |
| [TCC-036](https://github.com/guyreams/tcc-os/issues/29) | Custom domain, TLS, and email domain authentication (SPF, DKIM, DMARC) | P0 | S | NFR-SEC-02 | Q9, TCC-016 |

### E4: Identity and access

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-040](https://github.com/guyreams/tcc-os/issues/30) | Sign-in with Google and email | P0 | L | FR-IAM-01 | TCC-014, TCC-020 |
| [TCC-041](https://github.com/guyreams/tcc-os/issues/31) | Roles and permissions: default-deny enforcement and an admin screen to assign roles | P0 | M | FR-IAM-02, FR-IAM-03 | TCC-040 |
| [TCC-042](https://github.com/guyreams/tcc-os/issues/32) | Require MFA for privileged roles | P0 | M | FR-IAM-04 | TCC-041 |
| [TCC-043](https://github.com/guyreams/tcc-os/issues/33) | Append-only audit log | P0 | M | FR-IAM-07 | TCC-013 |
| [TCC-044](https://github.com/guyreams/tcc-os/issues/34) | Deactivate accounts and sign out all sessions | P2 | S | FR-IAM-08 | TCC-040 |

---

## R1: Membership MVP

### E5: People and households

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-050](https://github.com/guyreams/tcc-os/issues/35) | Person, household, and guardianship data model | P0 | M | FR-MEM-01, FR-MEM-02 | TCC-013 |
| [TCC-051](https://github.com/guyreams/tcc-os/issues/36) | Guardian-managed minors: guardians add and manage children; no logins under 13 | P0 | M | FR-IAM-05, NFR-PRV-03 | TCC-040, TCC-050 |
| [TCC-052](https://github.com/guyreams/tcc-os/issues/37) | People directory for admins: search, filter, view, edit, with field visibility by role | P0 | L | FR-MEM-09, NFR-PRV-02 | TCC-041, TCC-050 |
| [TCC-053](https://github.com/guyreams/tcc-os/issues/38) | Self-service profile and household management | P0 | M | FR-MEM-08 | TCC-051 |
| [TCC-054](https://github.com/guyreams/tcc-os/issues/39) | CSV import with validation, preview, and duplicate review | P0 | L | FR-MEM-10 | TCC-050, Q1 |
| [TCC-055](https://github.com/guyreams/tcc-os/issues/40) | Duplicate detection and merge | P2 | M | FR-MEM-11 | TCC-052 |

### E6: Membership

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-060](https://github.com/guyreams/tcc-os/issues/41) | Configurable membership types | P0 | M | FR-MEM-03 | TCC-050, Q2 |
| [TCC-061](https://github.com/guyreams/tcc-os/issues/42) | Membership lifecycle and status, including scheduled status changes | P0 | M | FR-MEM-05 | TCC-060 |
| [TCC-062](https://github.com/guyreams/tcc-os/issues/43) | Public join flow | P0 | L | FR-MEM-04 | TCC-061, TCC-064, TCC-070 |
| [TCC-063](https://github.com/guyreams/tcc-os/issues/44) | Renewal reminders and online renewal | P0 | M | FR-MEM-06 | TCC-061, TCC-090 |
| [TCC-064](https://github.com/guyreams/tcc-os/issues/45) | Versioned waivers and policies; acceptance capture, including by guardians | P0 | M | FR-MEM-07, NFR-PRV-04 | TCC-050, Q8 |
| [TCC-065](https://github.com/guyreams/tcc-os/issues/46) | Scholarship and fee-waiver memberships | P1 | S | FR-MEM-12 | TCC-061 |
| [TCC-066](https://github.com/guyreams/tcc-os/issues/47) | US Chess ID validation and rating lookup | P3 | M | FR-MEM-13 | Q18 |

### E7: Payments

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-070](https://github.com/guyreams/tcc-os/issues/48) | Payment processor integration: hosted checkout and idempotent webhooks | P0 | L | FR-PAY-01, FR-PAY-05 | TCC-015, TCC-071 |
| [TCC-071](https://github.com/guyreams/tcc-os/issues/49) | Payment and line-item model | P0 | M | FR-PAY-03 | TCC-050 |
| [TCC-072](https://github.com/guyreams/tcc-os/issues/50) | Record offline payments | P0 | S | FR-PAY-02 | TCC-071 |
| [TCC-073](https://github.com/guyreams/tcc-os/issues/51) | Emailed receipts | P0 | S | FR-PAY-04 | TCC-070, TCC-090 |
| [TCC-074](https://github.com/guyreams/tcc-os/issues/52) | Refunds | P1 | M | FR-PAY-06 | TCC-070 |

### E8: Club night check-in

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-080](https://github.com/guyreams/tcc-os/issues/53) | Events and recurring series (admin screens) | P0 | M | FR-EVT-01, FR-EVT-02 | TCC-041 |
| [TCC-081](https://github.com/guyreams/tcc-os/issues/54) | Check-in screen for phones and tablets | P0 | L | FR-EVT-03, NFR-UX-02 | TCC-061, TCC-080 |
| [TCC-082](https://github.com/guyreams/tcc-os/issues/55) | Attendance history | P0 | S | FR-EVT-04 | TCC-081 |
| [TCC-083](https://github.com/guyreams/tcc-os/issues/56) | Drop-in fees at check-in | P1 | M | FR-EVT-05 | TCC-072, TCC-081 |

### E9: Email, administration, and reports

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-090](https://github.com/guyreams/tcc-os/issues/57) | Transactional email: provider integration, templates, local mail catcher | P0 | M | FR-COM-01 | TCC-016, TCC-021, TCC-036 |
| [TCC-091](https://github.com/guyreams/tcc-os/issues/58) | Communication preferences and unsubscribe | P0 | M | FR-COM-02 | TCC-090 |
| [TCC-092](https://github.com/guyreams/tcc-os/issues/59) | Club settings | P0 | S | FR-ADM-01 | TCC-041 |
| [TCC-093](https://github.com/guyreams/tcc-os/issues/60) | Admin dashboard | P0 | M | FR-FIN-01 | TCC-061, TCC-071 |
| [TCC-094](https://github.com/guyreams/tcc-os/issues/61) | CSV exports (permission-checked and audit-logged) | P0 | S | FR-FIN-02 | TCC-043, TCC-052 |
| [TCC-095](https://github.com/guyreams/tcc-os/issues/62) | Audit log viewer | P0 | S | FR-ADM-03 | TCC-043 |
| [TCC-096](https://github.com/guyreams/tcc-os/issues/63) | Full data export of the club's data | P0 | M | FR-ADM-02 | TCC-050, TCC-071 |
| [TCC-097](https://github.com/guyreams/tcc-os/issues/64) | Delete or anonymize a person on request | P2 | M | FR-ADM-04 | TCC-050, Q14 |
| [TCC-098](https://github.com/guyreams/tcc-os/issues/65) | Rate limiting and bot protection on public forms | P1 | S | NFR-SEC-07 | TCC-062 |

---

## R2: Events and communications

### E10: Event registration

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-100](https://github.com/guyreams/tcc-os/issues/66) | Public and member calendar views with visibility rules | P0 | M | FR-EVT-01 | TCC-080 |
| [TCC-101](https://github.com/guyreams/tcc-os/issues/67) | Online registration with capacity and waitlist | P0 | L | FR-EVT-06 | TCC-100 |
| [TCC-102](https://github.com/guyreams/tcc-os/issues/68) | Event fees with member and non-member prices | P0 | M | FR-EVT-07 | TCC-070, TCC-101 |
| [TCC-103](https://github.com/guyreams/tcc-os/issues/69) | Discount codes | P1 | M | FR-PAY-07 | TCC-070 |
| [TCC-104](https://github.com/guyreams/tcc-os/issues/70) | Notify registrants of changes and cancellations | P1 | S | FR-EVT-08 | TCC-101 |
| [TCC-105](https://github.com/guyreams/tcc-os/issues/71) | iCal feed and embeddable event list | P1 | S | FR-EVT-09 | TCC-100 |
| [TCC-106](https://github.com/guyreams/tcc-os/issues/72) | Venues | P3 | S | FR-EVT-10 | TCC-080 |

### E11: Communications

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-110](https://github.com/guyreams/tcc-os/issues/73) | Segmented announcements, built or integrated per ADR TCC-016 | P0 | L | FR-COM-03 | TCC-091 |
| [TCC-111](https://github.com/guyreams/tcc-os/issues/74) | Message templates editable by admins | P1 | M | FR-COM-04 | TCC-090 |
| [TCC-112](https://github.com/guyreams/tcc-os/issues/75) | Opt-in SMS reminders | P3 | M | FR-COM-05 | — |

---

## R3: Tournaments and volunteers

### E12: Tournaments

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-120](https://github.com/guyreams/tcc-os/issues/76) | Research the import and export formats of the club's pairing software `good first issue` | P0 | S | FR-TRN-03, FR-TRN-04 | Q5 |
| [TCC-121](https://github.com/guyreams/tcc-os/issues/77) | Tournament and section setup | P0 | M | FR-TRN-01 | TCC-080 |
| [TCC-122](https://github.com/guyreams/tcc-os/issues/78) | Online entry with eligibility checks and bye requests | P0 | L | FR-TRN-02 | TCC-102, TCC-121 |
| [TCC-123](https://github.com/guyreams/tcc-os/issues/79) | Entrant export for pairing software | P0 | M | FR-TRN-03 | TCC-120, TCC-122 |
| [TCC-124](https://github.com/guyreams/tcc-os/issues/80) | Import and publish results | P1 | M | FR-TRN-04 | TCC-120 |
| [TCC-125](https://github.com/guyreams/tcc-os/issues/81) | Advance entry list with name-display options for minors | P1 | S | FR-TRN-05, NFR-PRV-03 | TCC-122 |
| [TCC-126](https://github.com/guyreams/tcc-os/issues/82) | Prize tracking | P3 | S | FR-TRN-06 | TCC-121 |

### E13: Volunteers

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-130](https://github.com/guyreams/tcc-os/issues/83) | Volunteer profiles | P0 | M | FR-VOL-01 | TCC-050 |
| [TCC-131](https://github.com/guyreams/tcc-os/issues/84) | Youth-protection clearance tracking with expiry reminders | P0 | M | FR-VOL-02 | TCC-130, Q7 |
| [TCC-132](https://github.com/guyreams/tcc-os/issues/85) | Shift sign-up and reminders | P1 | M | FR-VOL-03 | TCC-080, TCC-130 |
| [TCC-133](https://github.com/guyreams/tcc-os/issues/86) | TD and coaching certification tracking | P1 | S | FR-VOL-04 | TCC-130 |
| [TCC-134](https://github.com/guyreams/tcc-os/issues/87) | Volunteer hours and service-hours letters | P3 | M | FR-VOL-05 | TCC-132 |

---

## R4: Donations and finance

### E14: Donations

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-140](https://github.com/guyreams/tcc-os/issues/88) | Online donations, one-time and recurring, with designations | P0 | L | FR-DON-01, FR-PAY-09 | TCC-070, Q3 |
| [TCC-141](https://github.com/guyreams/tcc-os/issues/89) | Donation acknowledgments | P0 | M | FR-DON-02 | TCC-140 |
| [TCC-142](https://github.com/guyreams/tcc-os/issues/90) | Annual giving statements | P1 | M | FR-DON-03 | TCC-141 |
| [TCC-143](https://github.com/guyreams/tcc-os/issues/91) | In-kind donations | P1 | S | FR-DON-04 | TCC-140 |
| [TCC-144](https://github.com/guyreams/tcc-os/issues/92) | Campaigns and sponsors | P3 | M | FR-DON-05 | TCC-140 |
| [TCC-145](https://github.com/guyreams/tcc-os/issues/93) | Grant tracking | P3 | M | FR-DON-06 | — |

### E15: Finance and reporting

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-150](https://github.com/guyreams/tcc-os/issues/94) | Income report by category and period | P0 | M | FR-FIN-03 | TCC-071 |
| [TCC-151](https://github.com/guyreams/tcc-os/issues/95) | Export to accounting software | P1 | M | FR-FIN-04 | TCC-150, Q17 |
| [TCC-152](https://github.com/guyreams/tcc-os/issues/96) | Reconcile processor payouts | P1 | M | FR-PAY-08 | TCC-070 |
| [TCC-153](https://github.com/guyreams/tcc-os/issues/97) | Program and impact reports | P1 | M | FR-FIN-05 | TCC-082 |
| [TCC-154](https://github.com/guyreams/tcc-os/issues/98) | Automatic data retention | P1 | M | NFR-PRV-05 | TCC-097, Q14 |
| [TCC-155](https://github.com/guyreams/tcc-os/issues/99) | Recurring membership payments | P3 | M | FR-PAY-09 | TCC-070 |
| [TCC-156](https://github.com/guyreams/tcc-os/issues/100) | Expense reimbursement requests | P3 | L | FR-FIN-06 | — |
| [TCC-157](https://github.com/guyreams/tcc-os/issues/101) | Year-end report pack | P3 | M | FR-FIN-07 | TCC-150 |

---

## R5: Programs and operations

Youth-protection clearance tracking (TCC-131) must be live before programs for minors open.

### E16: Classes and scholastic programs

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-160](https://github.com/guyreams/tcc-os/issues/102) | Programs, classes, and sessions | P0 | L | FR-EDU-01 | TCC-080 |
| [TCC-161](https://github.com/guyreams/tcc-os/issues/103) | Online enrollment by guardians | P0 | M | FR-EDU-02 | TCC-102, TCC-160 |
| [TCC-162](https://github.com/guyreams/tcc-os/issues/104) | Coach rosters and attendance from a phone | P0 | M | FR-EDU-03 | TCC-160 |
| [TCC-163](https://github.com/guyreams/tcc-os/issues/105) | Restricted medical, allergy, and emergency information on rosters | P0 | S | FR-EDU-04, NFR-PRV-02 | TCC-162 |
| [TCC-164](https://github.com/guyreams/tcc-os/issues/106) | Student progress tracking | P3 | L | FR-EDU-05 | TCC-162 |
| [TCC-165](https://github.com/guyreams/tcc-os/issues/107) | Partner schools and organizations | P3 | M | FR-EDU-06 | — |

### E17: Inventory and governance

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-170](https://github.com/guyreams/tcc-os/issues/108) | Equipment catalog | P3 | M | FR-INV-01 | — |
| [TCC-171](https://github.com/guyreams/tcc-os/issues/109) | Equipment check-out and check-in | P3 | M | FR-INV-02 | TCC-170 |
| [TCC-172](https://github.com/guyreams/tcc-os/issues/110) | Document library with role-based access | P3 | M | FR-GOV-01 | TCC-041 |
| [TCC-173](https://github.com/guyreams/tcc-os/issues/111) | Board roster and terms | P3 | S | FR-GOV-02 | — |

---

## Icebox

Ideas we're not planning yet. Move one into a release by pull request, with a reason.

- Limited logins for juniors aged 13–17 (`FR-IAM-06`)
- Offline check-in with later sync (`NFR-REL-04`)
- Spanish translation (once strings are externalized by TCC-028)
- Link members' Lichess and Chess.com accounts; club online events
- Built-in pairing engine (`FR-TRN-07`, Won't for now)
- Online board elections (`FR-GOV-03`, Won't for now)
- Native mobile apps (non-goal)

---

## Ready to start: R0 details

Acceptance criteria for the first items, so work can begin now. Other items get acceptance criteria in their issue before work starts.

### TCC-001: Choose a license

- The maintainer chooses a license. Common choices: MIT or Apache-2.0 (permissive), or AGPL-3.0 (modified versions run as a service must publish their source).
- `LICENSE` is at the repository root, and the README's License section is updated.

### TCC-002: Community files `good first issue`

- `CODE_OF_CONDUCT.md`, for example based on the Contributor Covenant, with a contact method for reports.
- `SECURITY.md` asks people to report vulnerabilities through GitHub's private vulnerability reporting, never in public issues.
- Issue templates: bug report, requirement change, and question.
- Pull request template with a checklist: linked `TCC-###` or issue, tests added or updated, docs updated, and no secrets or real personal data.

### TCC-003: Repository settings

- `main` is protected: changes need a pull request with at least one approval, force-push and deletion are blocked, and required status checks are added once TCC-023 is done.
- Dependabot alerts and version updates for npm, GitHub Actions, and Docker.
- Secret scanning with push protection, and private vulnerability reporting, are enabled.
- CodeQL runs on JavaScript and TypeScript.

### TCC-005: ADR process

- `docs/adr/README.md` explains when to write an ADR and lists all ADRs with their status.
- `docs/adr/0000-template.md` has the sections: context, decision, alternatives considered, consequences.
- ADR-0001, "Record architecture decisions", is accepted.

### TCC-010 to TCC-017: Architecture decisions

Every ADR:

- Compares at least two options against the requirements that matter most to us: maintainability by part-time volunteers (`G5`), security, monthly cost (`NFR-COST-02`), and portability (`NFR-OPS-10`).
- Includes a small spike or prototype where the choice is uncertain.
- Is merged after review by at least one other contributor.

Questions each ADR must answer:

| ID | Questions |
|---|---|
| TCC-010 | Which package manager and workspace tool? What's the folder layout? How are shared types built and consumed? |
| TCC-011 | Which framework (for example Fastify, NestJS, Hono, or Express)? REST with OpenAPI, or typed RPC (for example tRPC)? How is input validated (for example Zod)? What shape do errors take? |
| TCC-012 | A React single-page app (for example with Vite), or a full-stack framework (for example Next.js or React Router)? Which component library, and how good is its accessibility? |
| TCC-013 | Which data-access library (for example Prisma, Drizzle, or Kysely)? How are migrations written, reviewed, and run? How are audit events captured reliably, in the same transaction as the change? |
| TCC-014 | A managed identity service (for example Google Identity Platform) or a library (for example Auth.js or Better Auth)? How is MFA enforced for privileged roles? How are guardian-managed minors without logins modeled? How are sessions stored? What does it cost at our scale? |
| TCC-015 | Fees (including non-profit pricing), hosted checkout, recurring payments, refunds, webhook reliability, and payout reporting, for at least Stripe, Square, and PayPal. Does the club have an existing account? |
| TCC-016 | Which provider for transactional email? Do we build segmented announcements, or integrate a newsletter tool the club already uses? |
| TCC-017 | One Cloud Run service or two (API and web)? Which region? Which Cloud SQL tier? Minimum instances? How do scheduled jobs run? What's the estimated monthly cost for staging and for production? |

### TCC-020: Scaffold the monorepo

- Folder layout follows ADR TCC-010. TypeScript `strict` everywhere.
- ESLint and Prettier are configured, with one command to run each.
- `packages/shared` is imported by both `apps/api` and `apps/web`.
- One command starts the API and web app in watch mode.
- The README has a Getting Started section that works on Windows, macOS, and Linux.

### TCC-021: Local development environment

- `docker compose up` starts PostgreSQL and a local mail catcher (for example Mailpit).
- A seed command creates a synthetic club: households with guardians and minors, adult members, expired members, membership types, and a weekly club night. All names and contact details are generated fakes.
- A reset command drops and re-seeds the local database.

### TCC-022: Test setup

- A unit test runner (for example Vitest) for all packages.
- Integration tests run against a real PostgreSQL database in a container, not mocks.
- Playwright runs an end-to-end smoke test: the app loads and a seeded user can sign in.
- All tests run locally with one command.

### TCC-023: Continuous integration

- Runs on every pull request and every push to `main`: install, lint, type check, test, and build the container image.
- Any failure blocks the pull request.
- Dependencies are cached; a typical run takes under 10 minutes.

### TCC-024: Production container

- Multi-stage Dockerfile on a small base image; the app runs as a non-root user.
- Configured only through environment variables.
- `GET /healthz` returns 200 when the app can reach its database.
- `docker run` with a local `.env` file starts the app.

### TCC-025: Configuration and secrets

- Environment variables are validated against a schema at startup. The app refuses to start, with a clear message, if any are missing or invalid.
- `.env.example` documents every variable with safe placeholder values.
- In GCP, secrets come from Secret Manager and are never baked into images.

### TCC-030: GCP projects

- Separate staging and production projects, under a billing account owned by the club.
- At least two club administrators have owner access.
- Budget alerts at 50%, 90%, and 100% of the monthly target.

### TCC-031: Terraform for core infrastructure

- `infra/` defines Artifact Registry, Cloud Run, Cloud SQL, Secret Manager, a Cloud Storage bucket, and service accounts with least-privilege roles, for both environments.
- Terraform state is stored remotely in a Cloud Storage bucket with versioning.
- The README explains how to plan and apply changes.

### TCC-032: Continuous deployment

- A merge to `main` builds the image, pushes it to Artifact Registry, and deploys it to staging.
- Production deploys use the same image and require manual approval through a GitHub environment.
- GitHub Actions authenticates to GCP through Workload Identity Federation. No service account keys exist.

### TCC-040: Sign-in

- Users can sign in with Google and with email, as decided in ADR TCC-014, on staging.
- Users can sign out. Sessions expire after a configured period.
- The procedure for creating the first administrator is documented.

### TCC-041: Roles and permissions

- The roles in [Requirements §3](REQUIREMENTS.md#3-users-and-roles) exist, and a person can hold several.
- Every API endpoint checks permissions on the server, and anything not explicitly allowed is denied.
- Administrators assign and revoke roles in the app, and each change is audit-logged.
- Automated tests show that a member can't read another household's data.

### TCC-043: Audit log

- Creates, updates, deletes, and exports of personal or financial data, and role changes, write an audit event: actor, action, target, timestamp, and before and after values.
- The audit event is written in the same transaction as the change.
- The application can't update or delete audit events.

---

## Definition of Ready

An item is ready to start when:

- It has acceptance criteria.
- Its dependencies are done, or a plan exists to work around them.
- Any open question it depends on has an answer.
- It's size M or smaller, or the team has agreed to an L.

## Definition of Done

An item is done when:

- The acceptance criteria are met.
- The code has been reviewed and merged to `main`, and CI passed.
- Tests cover the new behavior.
- The change follows the relevant OWASP ASVS Level 1 checks (`NFR-SEC-01`) and collects no data beyond what the feature needs (`NFR-PRV-01`).
- New screens meet WCAG 2.2 AA and work on a phone. Volunteer-facing screens have been tried by someone who hadn't seen them before (`NFR-UX-03`).
- No secrets, real personal data, or personal data in logs were added.
- Documentation (README, ADRs, requirements) is updated where behavior or decisions changed.
- The change is deployed to staging and checked there.
