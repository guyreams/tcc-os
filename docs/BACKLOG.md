# TCC-OS Backlog

The work needed to deliver the [requirements](REQUIREMENTS.md), grouped into releases and epics. Every item is a [GitHub issue](https://github.com/guyreams/tcc-os/issues), and the [project board](https://github.com/users/guyreams/projects/1) tracks status, priority, and size.

This file is the roadmap. The issues are the source of truth for details, discussion, and status, and the board for current priority and size; the values below are the plan as of the last update. To add an item, open an issue with the next free `TCC-###` ID in its title, add it to the board, and add a row here.

Last updated: 2026-12-23

## How to read this backlog

- **ID**: `TCC-###`, linked to its issue. Permanent; never reused. Each release is a GitHub milestone, and each epic is an `epic:` label. An epic can span releases; its later items appear under "(continued)".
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

The order follows the club's priorities as of 2026-12-18. The board may reorder releases after R1. Items under **Future** are potential features that aren't scheduled; they stay P3 until the club moves them into a release.

| Release | Goal | Done when |
|---|---|---|
| **R0: Foundations** | A secure, deployable skeleton | A user can sign in to the staging app, roles are enforced, the audit log records changes, and every merge to `main` deploys to staging automatically. |
| **R1: Membership MVP** | Retire the membership spreadsheets and the Square site: memberships, class sign-up, the club schedule, and the public website run on TCC-OS | Existing members are imported; people join, pay, and renew online; families sign up and pay for classes; staff set the schedule and work from the admin area; volunteers check people in at club night; www.temeculachess.com points to TCC-OS, volunteers edit its pages and post articles, and the Square store is closed. |
| **R2: Tournaments** | Tournament registration, fees, postings, and results, connected to CaissaChess and US Chess | Players register and pay online with US Chess eligibility checks; registrations reach CaissaChess; postings, pairings, and results are published. |
| **R2b: Games, ratings, and Kibitz** | The club's games and each member's chess identities in one place | Members link their chess accounts and submit games; the club game database and leaderboard are live; Kibitz imports club games and identities. |
| **R3: Courses** | The rest of courses: check-in, rosters, discounts, and refunds | Coaches check students in from a phone and see rosters with restricted medical information; sibling discounts and the refund policy apply online; TD and coaching certifications are tracked. |
| **R4: Communications and content** | Email and SMS messaging, feedback and testimonials, photos, more article features, and a home page that features them | Staff message members and groups by email and SMS; families give feedback after classes and events; photos and testimonials are published with consent checks; articles can be scheduled, members-only, or emailed; the home page features the latest articles and photos. |
| **R5: Donations, volunteers, and operations** | Fundraising, the Treasurer's reporting, and club operations | Online donations with compliant acknowledgments; finance reports and accounting export; volunteer shifts; equipment and documents tracked. |
| **Future: Potential features** | Ideas the club may build later, tracked as issues but not scheduled | The club moves an item into a release. |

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
| [TCC-011](https://github.com/guyreams/tcc-os/issues/7) | ADR: API framework and API style | P0 | S | NFR-OPS-01, NFR-OPS-11 | TCC-005 |
| [TCC-012](https://github.com/guyreams/tcc-os/issues/8) | ADR: web UI framework and component library | P0 | S | NFR-UX-01, NFR-UX-02 | TCC-005 |
| [TCC-013](https://github.com/guyreams/tcc-os/issues/9) | ADR: database access, migrations, and audit capture | P0 | S | NFR-OPS-05, FR-IAM-07 | TCC-005 |
| [TCC-014](https://github.com/guyreams/tcc-os/issues/10) | ADR: authentication, MFA, and guardian-managed accounts | P0 | M | FR-IAM-01, FR-IAM-04, FR-IAM-05 | TCC-005 |
| [TCC-015](https://github.com/guyreams/tcc-os/issues/11) | ADR: payment processor (Stripe) | P0 | S | FR-PAY-01, NFR-SEC-05 | TCC-005 |
| [TCC-016](https://github.com/guyreams/tcc-os/issues/12) | ADR: email and SMS providers, and build or integrate for newsletters | P1 | S | FR-COM-01, FR-COM-03, FR-COM-05 | Q10 |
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
| [TCC-214](https://github.com/guyreams/tcc-os/issues/147) | Publish API documentation from the first endpoint, in the format ADR TCC-011 chooses | P1 | S | NFR-OPS-11 | TCC-011, TCC-020 |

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

R1 also replaces the Square Online site at www.temeculachess.com (decided 2026-12-17). The public site, course sign-up and payment, and the cutover move into R1, and the club stops using Square once each product sold there has a new home (TCC-224). Until R2 and R5, tournament entries are taken as paid event sign-ups in TCC-OS, and donations and sponsorships through a Stripe payment link; the Treasurer sends acknowledgments as today. The club's small range of merch is sold through Stripe payment links too (Q28). Members can pay monthly with a saved card (TCC-155). Because classes for minors open in TCC-OS in R1, youth-protection clearance tracking (TCC-131) moves to R1 too. Volunteers edit site pages from R1, so they can supply the content that can't be moved from the old site (TCC-225, decided 2026-12-18); this brings the content-management ADR (TCC-190) forward from R4. The club has no waivers or policies today, so TCC-226 writes them.

### E5: People and households

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-050](https://github.com/guyreams/tcc-os/issues/35) | Person, household, and guardianship data model | P0 | M | FR-MEM-01, FR-MEM-02 | TCC-013 |
| [TCC-051](https://github.com/guyreams/tcc-os/issues/36) | Guardian-managed minors: guardians add and manage children; no logins under 13 | P0 | M | FR-IAM-05, NFR-PRV-03 | TCC-040, TCC-050 |
| [TCC-052](https://github.com/guyreams/tcc-os/issues/37) | People directory for admins: search, filter, view, edit, with field visibility by role | P0 | L | FR-MEM-09, NFR-PRV-02 | TCC-041, TCC-050 |
| [TCC-053](https://github.com/guyreams/tcc-os/issues/38) | Self-service profile and household management | P0 | M | FR-MEM-08 | TCC-051 |
| [TCC-054](https://github.com/guyreams/tcc-os/issues/39) | CSV import with validation, preview, and duplicate review | P0 | L | FR-MEM-10 | TCC-050, Q1 |
| [TCC-055](https://github.com/guyreams/tcc-os/issues/40) | Duplicate detection and merge | P2 | M | FR-MEM-11 | TCC-052 |
| [TCC-212](https://github.com/guyreams/tcc-os/issues/148) | Linked chess identities on profiles (US Chess, FIDE, Chess.com, Lichess, Kibitz, other) | P1 | M | FR-MEM-15 | TCC-050 |
| [TCC-174](https://github.com/guyreams/tcc-os/issues/112) | Profile extras: photo and visibility settings | P3 | S | FR-MEM-14 | TCC-053 |

### E6: Membership

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-060](https://github.com/guyreams/tcc-os/issues/41) | Configurable membership types | P0 | M | FR-MEM-03 | TCC-050, Q2 |
| [TCC-061](https://github.com/guyreams/tcc-os/issues/42) | Membership lifecycle and status, including scheduled status changes | P0 | M | FR-MEM-05 | TCC-060 |
| [TCC-062](https://github.com/guyreams/tcc-os/issues/43) | Public join flow | P0 | L | FR-MEM-04 | TCC-061, TCC-064, TCC-070 |
| [TCC-063](https://github.com/guyreams/tcc-os/issues/44) | Renewal reminders and online renewal | P0 | M | FR-MEM-06 | TCC-061, TCC-090 |
| [TCC-064](https://github.com/guyreams/tcc-os/issues/45) | Versioned waivers and policies; acceptance capture, including by guardians | P0 | M | FR-MEM-07, NFR-PRV-04, NFR-PRV-09 | TCC-050, Q8 |
| [TCC-065](https://github.com/guyreams/tcc-os/issues/46) | Scholarship and fee-waiver memberships | P1 | S | FR-MEM-12 | TCC-061 |
| [TCC-208](https://github.com/guyreams/tcc-os/issues/149) | First-visit path: free open play and first lesson with no account or booking, and guest visits recorded at check-in | P1 | M | FR-MEM-16 | TCC-080, TCC-081, TCC-101 |
| [TCC-226](https://github.com/guyreams/tcc-os/issues/165) | Write the liability waiver, code of conduct, safe play policy, photo and media consent, and privacy policy, and get the text approved | P0 | S | FR-MEM-07, FR-CMS-10, NFR-PRV-04 | — |

### E7: Payments

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-070](https://github.com/guyreams/tcc-os/issues/48) | Payment processor integration: hosted checkout and idempotent webhooks | P0 | L | FR-PAY-01, FR-PAY-05 | TCC-015, TCC-071 |
| [TCC-071](https://github.com/guyreams/tcc-os/issues/49) | Payment and line-item model | P0 | M | FR-PAY-03 | TCC-050 |
| [TCC-072](https://github.com/guyreams/tcc-os/issues/50) | Record offline payments | P0 | S | FR-PAY-02 | TCC-071 |
| [TCC-073](https://github.com/guyreams/tcc-os/issues/51) | Emailed receipts | P0 | S | FR-PAY-04 | TCC-070, TCC-090 |
| [TCC-074](https://github.com/guyreams/tcc-os/issues/52) | Refunds | P1 | M | FR-PAY-06 | TCC-070 |
| [TCC-155](https://github.com/guyreams/tcc-os/issues/99) | Recurring membership payments with saved cards | P1 | M | FR-PAY-09 | TCC-061, TCC-070 |
| [TCC-224](https://github.com/guyreams/tcc-os/issues/150) | Retire the Square store: tournament entries as paid event sign-ups, and donations and merch by Stripe payment links, until R2 and R5; then close it | P0 | S | FR-CMS-07 | TCC-102, TCC-196 |

### E8: Club schedule and check-in

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-080](https://github.com/guyreams/tcc-os/issues/53) | Club schedule: events and recurring series (admin screens) | P0 | M | FR-EVT-01, FR-EVT-02 | TCC-041 |
| [TCC-100](https://github.com/guyreams/tcc-os/issues/66) | Public and member schedule views (calendar and list) with visibility rules | P0 | M | FR-EVT-01 | TCC-080 |
| [TCC-105](https://github.com/guyreams/tcc-os/issues/71) | iCal feed of the public schedule | P1 | S | FR-EVT-09 | TCC-100 |
| [TCC-081](https://github.com/guyreams/tcc-os/issues/54) | Check-in screen for phones and tablets | P0 | L | FR-EVT-03, NFR-UX-02 | TCC-061, TCC-080 |
| [TCC-082](https://github.com/guyreams/tcc-os/issues/55) | Attendance history | P0 | S | FR-EVT-04 | TCC-081 |
| [TCC-083](https://github.com/guyreams/tcc-os/issues/56) | Drop-in fees at check-in | P1 | M | FR-EVT-05 | TCC-072, TCC-081 |
| [TCC-209](https://github.com/guyreams/tcc-os/issues/151) | Audience tags on events and a schedule filter | P1 | S | FR-EVT-11 | TCC-080 |
| [TCC-210](https://github.com/guyreams/tcc-os/issues/152) | Guardian check-in by QR code or wall tablet | P1 | M | FR-EVT-12 | TCC-081 |

### E9: Admin area, email, and reports

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-175](https://github.com/guyreams/tcc-os/issues/113) | Staff admin area: navigation and menus by role, and search across people and events | P0 | M | FR-ADM-05 | TCC-041 |
| [TCC-090](https://github.com/guyreams/tcc-os/issues/57) | Transactional email: provider integration, templates, local mail catcher | P0 | M | FR-COM-01 | TCC-016, TCC-021, TCC-036 |
| [TCC-091](https://github.com/guyreams/tcc-os/issues/58) | Communication preferences and unsubscribe | P0 | M | FR-COM-02 | TCC-090 |
| [TCC-092](https://github.com/guyreams/tcc-os/issues/59) | Club settings | P0 | S | FR-ADM-01 | TCC-041 |
| [TCC-093](https://github.com/guyreams/tcc-os/issues/60) | Admin dashboard | P0 | M | FR-FIN-01 | TCC-061, TCC-071 |
| [TCC-094](https://github.com/guyreams/tcc-os/issues/61) | CSV exports (permission-checked and audit-logged) | P0 | S | FR-FIN-02 | TCC-043, TCC-052 |
| [TCC-095](https://github.com/guyreams/tcc-os/issues/62) | Audit log viewer | P0 | S | FR-ADM-03 | TCC-043 |
| [TCC-096](https://github.com/guyreams/tcc-os/issues/63) | Full data export of the club's data | P0 | M | FR-ADM-02 | TCC-050, TCC-071 |
| [TCC-097](https://github.com/guyreams/tcc-os/issues/64) | Delete or anonymize a person on request | P2 | M | FR-ADM-04 | TCC-050, Q14 |
| [TCC-098](https://github.com/guyreams/tcc-os/issues/65) | Rate limiting and bot protection on public forms | P1 | S | NFR-SEC-07 | TCC-062 |

### E10: Event registration

Shared registration and fee handling, used by courses in R1 and tournaments in R2.

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-101](https://github.com/guyreams/tcc-os/issues/67) | Online registration with capacity and waitlist | P0 | L | FR-EVT-06 | TCC-100 |
| [TCC-102](https://github.com/guyreams/tcc-os/issues/68) | Registration fees with member and non-member prices | P0 | M | FR-EVT-07 | TCC-070, TCC-101 |

### E13: Volunteers

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-130](https://github.com/guyreams/tcc-os/issues/83) | Volunteer profiles | P0 | M | FR-VOL-01 | TCC-050 |
| [TCC-131](https://github.com/guyreams/tcc-os/issues/84) | Youth-protection clearance tracking with expiry reminders | P0 | M | FR-VOL-02 | TCC-130, Q7 |
| [TCC-233](https://github.com/guyreams/tcc-os/issues/178) | Background check before a TD, coach, or volunteer role becomes active; existing staff cleared by a deadline | P0 | M | FR-VOL-06, NFR-PRV-02 | TCC-041, TCC-131 |
| [TCC-234](https://github.com/guyreams/tcc-os/issues/180) | Onboarding checklist for TDs, coaches, and volunteers: CalVECHS waiver, Certifix Live Scan, DOJ result, and mandated-reporter training | P0 | M | FR-VOL-07 | TCC-131, TCC-233 |
| [TCC-235](https://github.com/guyreams/tcc-os/issues/181) | Employee status and ADP employee ID on staff records, with no pay or tax data | P1 | S | FR-VOL-08 | TCC-130, Q32 |

### E16: Courses

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-160](https://github.com/guyreams/tcc-os/issues/102) | Courses and their sessions on the club schedule | P0 | L | FR-EDU-01 | TCC-080 |
| [TCC-185](https://github.com/guyreams/tcc-os/issues/123) | Course fees: whole-course and drop-in prices, member and non-member rates | P0 | M | FR-EDU-07 | TCC-102, TCC-160 |
| [TCC-161](https://github.com/guyreams/tcc-os/issues/103) | Online course registration and payment, with a waitlist | P0 | M | FR-EDU-02 | TCC-101, TCC-185 |

### E18: Content and website

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-215](https://github.com/guyreams/tcc-os/issues/153) | Design comps: four home page directions, a pre-vote, then a club vote; workflow diagrams independent of the design | P0 | S | FR-CMS-04 | — |
| [TCC-190](https://github.com/guyreams/tcc-os/issues/128) | ADR: content management (built in or headless CMS) for site pages, articles, and photos, and photo storage, resizing, and delivery | P0 | S | FR-CMS-01, FR-CMS-02, FR-CMS-04 | TCC-005 |
| [TCC-206](https://github.com/guyreams/tcc-os/issues/154) | Basic public site: home, schedule, classes, and join pages in the chosen design | P0 | L | FR-CMS-04 | TCC-012, TCC-100, TCC-190, TCC-215 |
| [TCC-225](https://github.com/guyreams/tcc-os/issues/166) | Site pages that staff and volunteers edit: page text and images, and new simple pages such as About | P0 | M | FR-CMS-04 | TCC-190, TCC-206 |
| [TCC-191](https://github.com/guyreams/tcc-os/issues/129) | Basic articles: write and publish with categories and images, an articles page and article pages, the latest articles and a pinned announcement on the home page | P1 | M | FR-CMS-01 | TCC-190, TCC-225 |
| [TCC-211](https://github.com/guyreams/tcc-os/issues/155) | Public policies page and private concern form | P1 | S | FR-CMS-10 | TCC-206 |
| [TCC-227](https://github.com/guyreams/tcc-os/issues/170) | Ask for Google reviews: a review link on the site and in the follow-up emails after a first visit, a course, or a tournament, sent to everyone alike | P2 | S | FR-CMS-11 | TCC-090, TCC-206, Q31 |
| [TCC-196](https://github.com/guyreams/tcc-os/issues/134) | Website cutover from www.temeculachess.com: content migration, redirects, domain move | P0 | M | FR-CMS-07 | TCC-206, TCC-225, TCC-226, Q20 |

---

## R2: Tournaments

### E10: Event registration (continued)

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-103](https://github.com/guyreams/tcc-os/issues/69) | Discount codes | P1 | M | FR-PAY-07 | TCC-070 |
| [TCC-104](https://github.com/guyreams/tcc-os/issues/70) | Notify registrants of changes and cancellations | P1 | S | FR-EVT-08 | TCC-101 |
| [TCC-106](https://github.com/guyreams/tcc-os/issues/72) | Venues | P3 | S | FR-EVT-10 | TCC-080 |

### E12: Tournaments

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-120](https://github.com/guyreams/tcc-os/issues/76) | Research: CaissaChess API documentation, test access, and supported operations | P0 | S | FR-INT-01 | Q21 |
| [TCC-176](https://github.com/guyreams/tcc-os/issues/114) | Research: US Chess API documentation, API key, terms of use, and test access | P1 | S | FR-INT-03, FR-VOL-04 | Q22 |
| [TCC-177](https://github.com/guyreams/tcc-os/issues/115) | ADR: integration design for CaissaChess and US Chess (systems of record, sync, retries, credentials) | P0 | S | FR-INT-05, FR-INT-06, FR-INT-07, NFR-SEC-08 | TCC-120 |
| [TCC-178](https://github.com/guyreams/tcc-os/issues/116) | CaissaChess client: create and link tournaments, sync log, retries, and an error view for staff | P0 | L | FR-INT-01, FR-INT-05 | TCC-177 |
| [TCC-179](https://github.com/guyreams/tcc-os/issues/117) | Player lookup through CaissaChess (US Chess ID, ratings, membership expiry), with scheduled refresh | P0 | M | FR-INT-02, FR-INT-05 | TCC-177, TCC-178 |
| [TCC-121](https://github.com/guyreams/tcc-os/issues/77) | Tournament and section setup, created or linked in CaissaChess | P0 | M | FR-TRN-01 | TCC-080, TCC-178 |
| [TCC-180](https://github.com/guyreams/tcc-os/issues/118) | Tournament postings: public announcement pages and a tournaments list | P0 | M | FR-TRN-08 | TCC-100, TCC-121 |
| [TCC-122](https://github.com/guyreams/tcc-os/issues/78) | Online tournament registration with entry fees, eligibility checks, and bye requests | P0 | L | FR-TRN-02 | TCC-102, TCC-121, TCC-179 |
| [TCC-123](https://github.com/guyreams/tcc-os/issues/79) | Send registrations, withdrawals, and byes to CaissaChess, with a CSV fallback | P0 | M | FR-TRN-03, FR-INT-01, NFR-PRV-09 | TCC-122, TCC-178 |
| [TCC-124](https://github.com/guyreams/tcc-os/issues/80) | Post pairings, standings, and final results from CaissaChess | P0 | M | FR-TRN-04, FR-TRN-09, FR-INT-01 | TCC-178, TCC-180 |
| [TCC-125](https://github.com/guyreams/tcc-os/issues/81) | Advance entry list with name-display options for minors | P1 | S | FR-TRN-05, NFR-PRV-03 | TCC-122 |
| [TCC-181](https://github.com/guyreams/tcc-os/issues/119) | Submit CaissaChess's rating-report files to US Chess, if the US Chess API allows it | P2 | M | FR-INT-03 | TCC-124, TCC-176 |
| [TCC-182](https://github.com/guyreams/tcc-os/issues/120) | Rated results and rating changes on profiles and tournament pages | P2 | M | FR-INT-03 | TCC-124, TCC-179 |
| [TCC-126](https://github.com/guyreams/tcc-os/issues/82) | Prize tracking | P3 | S | FR-TRN-06 | TCC-121 |
| [TCC-183](https://github.com/guyreams/tcc-os/issues/121) | Sell US Chess memberships during tournament registration | P3 | M | FR-INT-04 | TCC-122, TCC-176 |
| [TCC-184](https://github.com/guyreams/tcc-os/issues/122) | Submit tournaments to US Chess as Tournament Life Announcements | P3 | S | FR-TRN-10 | TCC-176, TCC-180 |
| [TCC-199](https://github.com/guyreams/tcc-os/issues/138) | Keep CaissaChess's club member list in sync with active memberships | P2 | M | FR-INT-08 | TCC-061, TCC-178 |

### E6: Membership (continued)

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-066](https://github.com/guyreams/tcc-os/issues/47) | US Chess ID, ratings, and membership expiry on member profiles | P1 | M | FR-MEM-13 | TCC-179 |

---

## R2b: Games, ratings, and Kibitz

### E20: Games, ratings, and Kibitz

See the [Kibitz integration notes](integrations/kibitz.md).

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-216](https://github.com/guyreams/tcc-os/issues/156) | Game submission (PGN) linked to event, round, and opponent | P0 | M | FR-GAM-01 | TCC-124 |
| [TCC-217](https://github.com/guyreams/tcc-os/issues/157) | Club game database: search, player and event pages, head-to-head | P0 | L | FR-GAM-02 | TCC-216 |
| [TCC-218](https://github.com/guyreams/tcc-os/issues/158) | PGN export per member and per event with the tags Kibitz needs | P0 | S | FR-GAM-03 | TCC-217 |
| [TCC-219](https://github.com/guyreams/tcc-os/issues/159) | Identity map export for Kibitz | P1 | S | FR-GAM-04 | TCC-212 |
| [TCC-220](https://github.com/guyreams/tcc-os/issues/160) | Leaderboard, rating gains, most active players, honor roll | P1 | M | FR-GAM-06 | TCC-066, TCC-212 |
| [TCC-221](https://github.com/guyreams/tcc-os/issues/161) | Challenge ladder with a monthly limit | P2 | M | FR-GAM-07 | TCC-220 |
| [TCC-222](https://github.com/guyreams/tcc-os/issues/162) | Pull members' online games from Chess.com and Lichess, with consent | P2 | M | FR-GAM-08 | TCC-212 |
| [TCC-223](https://github.com/guyreams/tcc-os/issues/163) | Kibitz analysis for members, run as a separate process | P3 | L | FR-GAM-05 | TCC-218, Q30 |

---

## R3: Courses

### E16: Courses (continued)

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-162](https://github.com/guyreams/tcc-os/issues/104) | Course check-in: rosters and session attendance on a phone or tablet | P0 | M | FR-EDU-03 | TCC-160 |
| [TCC-163](https://github.com/guyreams/tcc-os/issues/105) | Restricted medical, allergy, and emergency information on rosters | P0 | S | FR-EDU-04, NFR-PRV-02 | TCC-162 |
| [TCC-186](https://github.com/guyreams/tcc-os/issues/124) | Sibling and multi-course discounts, and course scholarships | P1 | M | FR-EDU-08 | TCC-065, TCC-185 |
| [TCC-187](https://github.com/guyreams/tcc-os/issues/125) | Course refund and credit policy | P1 | S | FR-EDU-09 | TCC-074, TCC-161, Q24 |
| [TCC-164](https://github.com/guyreams/tcc-os/issues/106) | Student progress tracking | P3 | L | FR-EDU-05 | TCC-162 |

### E13: Volunteers (continued)

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-133](https://github.com/guyreams/tcc-os/issues/86) | TD and coaching certification tracking | P1 | S | FR-VOL-04 | TCC-130, TCC-176 |

---

## R4: Communications and content

### E11: Communications

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-110](https://github.com/guyreams/tcc-os/issues/73) | Segmented announcements, built or integrated per ADR TCC-016 | P0 | L | FR-COM-03 | TCC-091 |
| [TCC-188](https://github.com/guyreams/tcc-os/issues/126) | Message an individual, household, or group (course families, tournament players) from the admin area | P0 | M | FR-COM-06 | TCC-090, TCC-175 |
| [TCC-112](https://github.com/guyreams/tcc-os/issues/75) | Opt-in SMS for reminders, announcements, and messages, through the provider chosen in TCC-016 | P1 | M | FR-COM-05 | TCC-016, TCC-091 |
| [TCC-111](https://github.com/guyreams/tcc-os/issues/74) | Message templates editable by admins | P1 | M | FR-COM-04 | TCC-090 |
| [TCC-228](https://github.com/guyreams/tcc-os/issues/171) | Feedback surveys after a first visit, a course, or a tournament, with results for staff and coaches | P1 | M | FR-COM-08 | TCC-090, TCC-101 |
| [TCC-231](https://github.com/guyreams/tcc-os/issues/175) | Email an article to members or a segment, with a link back to the site | P2 | S | FR-CMS-14 | TCC-110, TCC-191 |

### E18: Content and website (continued)

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-232](https://github.com/guyreams/tcc-os/issues/176) | Articles: schedule publishing ahead, and members-only articles | P1 | S | FR-CMS-01, FR-CMS-05 | TCC-191 |
| [TCC-192](https://github.com/guyreams/tcc-os/issues/130) | Photo albums: bulk upload from a phone, captions, automatic resizing, location data removed | P0 | L | FR-CMS-02, NFR-PRV-08 | TCC-190 |
| [TCC-193](https://github.com/guyreams/tcc-os/issues/131) | Photo consent checks before publishing | P0 | M | FR-CMS-03, NFR-PRV-03 | TCC-064, TCC-192 |
| [TCC-194](https://github.com/guyreams/tcc-os/issues/132) | Home page that features the latest articles, photos, and tournaments, building on the R1 site and its page editing | P0 | L | FR-CMS-04 | TCC-180, TCC-191, TCC-225 |
| [TCC-195](https://github.com/guyreams/tcc-os/issues/133) | Search engines, social sharing, and page speed | P1 | M | FR-CMS-06, NFR-UX-05 | TCC-194 |
| [TCC-229](https://github.com/guyreams/tcc-os/issues/172) | Testimonials: submission with permission to publish, guardian consent for minors, staff approval, and display on the home, classes, and join pages | P1 | M | FR-CMS-12, NFR-PRV-03 | TCC-064, TCC-225 |
| [TCC-197](https://github.com/guyreams/tcc-os/issues/135) | Contact form with spam protection | P2 | S | FR-CMS-08 | TCC-098, TCC-194 |
| [TCC-198](https://github.com/guyreams/tcc-os/issues/136) | Member photo submissions with staff approval | P3 | M | FR-CMS-09 | TCC-193 |
| [TCC-230](https://github.com/guyreams/tcc-os/issues/173) | The club's Google rating and a few recent reviews on the site, with Google's attribution | P3 | S | FR-CMS-13 | TCC-194, TCC-227 |

---

## R5: Donations, volunteers, and operations

### E14: Donations

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-140](https://github.com/guyreams/tcc-os/issues/88) | Online donations, one-time and recurring, with designations | P0 | L | FR-DON-01, FR-PAY-09 | TCC-070 |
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
| [TCC-156](https://github.com/guyreams/tcc-os/issues/100) | Expense reimbursement requests | P3 | L | FR-FIN-06 | — |
| [TCC-157](https://github.com/guyreams/tcc-os/issues/101) | Year-end report pack | P3 | M | FR-FIN-07 | TCC-150 |

### E13: Volunteers (continued)

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-132](https://github.com/guyreams/tcc-os/issues/85) | Shift sign-up and reminders | P1 | M | FR-VOL-03 | TCC-080, TCC-130 |
| [TCC-134](https://github.com/guyreams/tcc-os/issues/87) | Volunteer hours and service-hours letters | P3 | M | FR-VOL-05 | TCC-132 |

### E17: Inventory and governance

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-170](https://github.com/guyreams/tcc-os/issues/108) | Equipment catalog | P3 | M | FR-INV-01 | — |
| [TCC-171](https://github.com/guyreams/tcc-os/issues/109) | Equipment check-out and check-in | P3 | M | FR-INV-02 | TCC-170 |
| [TCC-172](https://github.com/guyreams/tcc-os/issues/110) | Document library with role-based access | P3 | M | FR-GOV-01 | TCC-041 |
| [TCC-173](https://github.com/guyreams/tcc-os/issues/111) | Board roster and terms | P3 | S | FR-GOV-02 | — |

---

## Future: Potential features

Not an immediate requirement. These items are on the board so they can be discussed and estimated, but none are scheduled.

### E19: TD console

Lets TDs run tournaments entirely from TCC-OS, using CaissaChess's pairing engine through its API, instead of switching to a separate tool. See the [integration notes](integrations/caissachess.md#future-a-td-console-in-tcc-os).

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-200](https://github.com/guyreams/tcc-os/issues/139) | Research: how TDs run tournament day in CaissaChess, and what a TD console must cover | P3 | S | FR-TRN-11 | Q26 |
| [TCC-201](https://github.com/guyreams/tcc-os/issues/140) | ADR: TD console design (token scope, crediting actions to TDs, edits made directly in CaissaChess, venue connectivity) | P3 | S | FR-INT-09, NFR-SEC-08 | TCC-177, TCC-200 |
| [TCC-202](https://github.com/guyreams/tcc-os/issues/141) | TD console: tournament dashboard with check-in, late entries, byes, and withdrawals | P3 | L | FR-TRN-11 | TCC-123, TCC-201 |
| [TCC-203](https://github.com/guyreams/tcc-os/issues/142) | Pair rounds with CaissaChess's engine: preview, adjust, confirm, and roll back | P3 | L | FR-TRN-12, FR-INT-09 | TCC-202 |
| [TCC-204](https://github.com/guyreams/tcc-os/issues/143) | Enter and correct results; standings with tiebreaks | P3 | M | FR-TRN-13 | TCC-203 |
| [TCC-205](https://github.com/guyreams/tcc-os/issues/144) | Prizes, round notifications, and rating-report files from the TD console | P3 | M | FR-TRN-14 | TCC-204 |

### E11: Communications (continued)

Messages go by email and SMS for now (Q25).

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-189](https://github.com/guyreams/tcc-os/issues/127) | In-app announcements and messages | P3 | M | FR-COM-07 | TCC-110, TCC-188 |

### E16: Courses (continued)

School club programs are a distant ambition (Q29).

| ID | Item | Pri | Size | Reqs | Depends |
|---|---|---|---|---|---|
| [TCC-165](https://github.com/guyreams/tcc-os/issues/107) | Partner schools and organizations | P3 | M | FR-EDU-06 | — |

---

## Icebox

Ideas we're not planning yet. Move one into a release by pull request, with a reason.

- Limited logins for juniors aged 13–17 (`FR-IAM-06`)
- Offline check-in with later sync (`NFR-REL-04`)
- Spanish or other translations (English only for now, Q13; strings are externalized by TCC-028)
- Club online events on Lichess or Chess.com
- Built-in pairing engine (`FR-TRN-07`, Won't for now)
- Online board elections (`FR-GOV-03`, Won't for now)
- FIDE rating reports (`FR-INT-10`, Won't for now: the FIDE TD submits them through their own process)
- Native mobile apps (non-goal)
- Camera capture of moves over the board, instead of DGT boards (an idea only)
- One-click Meta ads for a new class or event from the admin area
- Private lessons and coach directory (`FR-EDU-10`), scholarship application (`FR-MEM-17`), sponsor a student (`FR-DON-07`), and marketing numbers (`FR-FIN-08`): requirements added in 0.7, not yet scheduled
- A shop for club merch in TCC-OS (`FR-PAY-10`); until then, Stripe payment links (Q28)
- Read employee status from ADP automatically (`FR-VOL-08`; the club uses RUN Powered by ADP, which ADP API Central does not cover; RUN's APIs need the ADP Marketplace partner program)
- Read and reply to Google reviews from the admin area (Google's API for this needs an approved access request; staff reply in Google Business Profile for now)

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
| TCC-011 | Which framework (for example Fastify, NestJS, Hono, or Express)? REST with OpenAPI, or typed RPC (for example tRPC)? How is input validated (for example Zod)? What shape do errors take? How is the API documented so other club software, such as Kibitz, can use it (`NFR-OPS-11`)? |
| TCC-012 | A React single-page app (for example with Vite), or a full-stack framework (for example Next.js or React Router)? Which component library, and how good is its accessibility? |
| TCC-013 | Which data-access library (for example Prisma, Drizzle, or Kysely)? How are migrations written, reviewed, and run? How are audit events captured reliably, in the same transaction as the change? |
| TCC-014 | A managed identity service (for example Google Identity Platform) or a library (for example Auth.js or Better Auth)? How is MFA enforced for privileged roles? How are guardian-managed minors without logins modeled? How are sessions stored? What does it cost at our scale? |
| TCC-015 | The club chose Stripe (2026-12-17) and stops using Square in R1. Record why, and settle: non-profit pricing, hosted checkout, saved cards and recurring payments (needed in R1, Q27), refunds, webhook reliability, and payout reporting. |
| TCC-016 | Which providers for transactional email and for SMS (for example SendGrid for email and Twilio for SMS, or one vendor for both)? How are SMS opt-in and opt-out recorded, and what registration does US business texting need (A2P 10DLC or toll-free verification)? Do we build segmented announcements, or integrate a newsletter tool the club already uses? |
| TCC-017 | One Cloud Run service or two (API and web)? Which region? Which Cloud SQL tier? Minimum instances? How do scheduled jobs run? How are the public website and photos served (for example, through Cloud CDN)? What's the estimated monthly cost for staging and for production? |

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
