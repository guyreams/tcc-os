# TCC-OS Requirements

**Temecula Chess Club Operating System**

| | |
|---|---|
| Status | Draft for review |
| Version | 0.2 |
| Last updated | 2026-12-16 |
| Related | [Backlog](BACKLOG.md) · [Contributing](../CONTRIBUTING.md) |

---

## 1. Introduction

### 1.1 Purpose

TCC-OS is the operating system for the Temecula Chess Club, a volunteer-run non-profit. It brings the club's day-to-day work into one place: people and families, membership and dues, club nights and check-in, events and tournaments, volunteers, donations, and communications. A small team of volunteers should be able to run the club with less manual work and better records.

This document says **what** the system must do and the qualities it must have. It avoids prescribing implementation, except for the constraints in [§8](#8-technical-constraints-and-proposed-architecture). Technical decisions are recorded as Architecture Decision Records (ADRs) in `docs/adr/`.

### 1.2 How to read this document

- Each requirement has a permanent ID, such as `FR-MEM-04` (functional) or `NFR-SEC-03` (non-functional).
- Priorities use MoSCoW:
  - **Must**: required for the first release that includes the module.
  - **Should**: important; planned, but the release can ship without it.
  - **Could**: valuable if time allows.
  - **Won't (for now)**: explicitly out of scope, recorded so it isn't re-proposed without discussion.
- Releases (R0–R5) are defined in the [Backlog](BACKLOG.md#releases).
- Items marked **TBD** depend on an [open question](#11-open-questions).

### 1.3 How to change this document

Propose changes by pull request with a short explanation. Requirement IDs are never renumbered or reused; a requirement that's no longer wanted is marked *Withdrawn* with a reason. Add a line to the [document history](#13-document-history) for each substantive change.

---

## 2. Goals and non-goals

### 2.1 Goals

| ID | Goal |
|---|---|
| G1 | One trusted record of the club's people: members, families, guardians, volunteers, and donors. |
| G2 | Less volunteer admin time: online join, renewal, payment, registration, and fast check-in. |
| G3 | Accurate financial records for dues, fees, and donations, with receipts that meet non-profit requirements. |
| G4 | Protect personal data, especially data about minors. |
| G5 | Inexpensive to host and easy for part-time volunteer developers to maintain. |
| G6 | Useful reports for the board, grant applications, and annual filings. |

### 2.2 Non-goals

- An online chess-playing platform. Members already use existing sites for that.
- A tournament pairing engine. TCC-OS integrates with existing pairing software through import and export.
- A full double-entry accounting system. TCC-OS exports to the Treasurer's accounting software.
- Native mobile apps. The web app must work well on phones and tablets.
- Submitting rating reports to US Chess or FIDE. Tournament Directors keep doing this through their existing tools.

---

## 3. Users and roles

A person can hold several roles; for example, a parent can also be a volunteer and a board member. Roles are additive.

| Role | Who they are | Typical tasks |
|---|---|---|
| Public visitor | Anyone, not signed in | View public events, join the club, donate, register for public events |
| Member | Adult member | Manage own profile, renew, register for events, view own history |
| Guardian | Parent or legal guardian of a junior | Everything a member can do, for their whole household; consent on behalf of minors |
| Junior | Member under 18 | Normally no login; managed by a guardian (see `FR-IAM-05`, `FR-IAM-06`) |
| Volunteer | Helps run club activities | Sign up for shifts, run check-in, see rosters for assigned events |
| Coach | Teaches classes or programs | View class rosters, take attendance, record student progress |
| Tournament Director (TD) | Certified official running a tournament | Configure tournaments, manage entries, export to pairing software, publish results |
| Treasurer | Club officer responsible for finances | Payments, refunds, reconciliation, donor acknowledgments, financial reports |
| Board member | Elected director or officer | Dashboards and reports, policy and document management |
| Administrator | Trusted technical or operations lead | Configure the system, manage roles, review the audit log |

---

## 4. Scope and release plan

| Module | Summary | First release |
|---|---|---|
| Identity and access (IAM) | Sign-in, roles, guardian-managed accounts, audit log | R0 |
| People and membership (MEM) | People, households, membership types, join and renew, waivers | R1 |
| Payments (PAY) | Online and offline payments, receipts, refunds | R1 |
| Events and attendance (EVT) | Calendar, recurring events, check-in, registration | R1 (check-in), R2 (registration) |
| Communications (COM) | Transactional email, preferences, announcements | R1 (transactional), R2 (announcements) |
| Finance and reporting (FIN) | Dashboards, exports, income reports, accounting export | R1 (basic), R4 (finance) |
| Administration (ADM) | Settings, data export, audit log viewer | R1 |
| Tournaments (TRN) | Tournament setup, entries, pairing-software exchange, results | R3 |
| Volunteers (VOL) | Profiles, youth-protection clearances, shifts | R3 |
| Donations (DON) | Donations, acknowledgments, giving statements | R4 |
| Classes and scholastic (EDU) | Programs, enrollment, coach rosters, progress | R5 |
| Inventory (INV) | Equipment catalog and check-out | R5 |
| Governance (GOV) | Club documents, board roster | R5 |

The **minimum viable product (R1)** is: the club can stop keeping membership in spreadsheets. Existing members are imported, new members join and pay online, renewals are reminded and paid online, and volunteers check people in at club night and see who is current.

---

## 5. Functional requirements

### 5.1 Identity and access (IAM)

| ID | Requirement | Priority |
|---|---|---|
| FR-IAM-01 | Users can sign in with a Google account or with email-based sign-in (for example, a one-time link or code). The exact approach is decided by ADR. | Must |
| FR-IAM-02 | Access is controlled by the roles in [§3](#3-users-and-roles). Permissions are enforced on the server; anything not explicitly permitted is denied. | Must |
| FR-IAM-03 | Administrators can assign and revoke roles. Every change is recorded in the audit log. | Must |
| FR-IAM-04 | Roles that can see other people's personal data or any financial data require multi-factor authentication. | Must |
| FR-IAM-05 | A guardian's account manages the minors in their household. Children under 13 never have their own login. | Must |
| FR-IAM-06 | Juniors aged 13–17 can be given a limited login with guardian consent, for example to view their schedule. | Could |
| FR-IAM-07 | An audit log records every create, update, delete, and export of personal or financial data, and every permission change: who, what, when, and the before and after values. | Must |
| FR-IAM-08 | Administrators can deactivate an account. A deactivated user can't sign in; their records are kept. | Should |

### 5.2 People and membership (MEM)

| ID | Requirement | Priority |
|---|---|---|
| FR-MEM-01 | Keep a record for each person: name, preferred name, email, phone, address, date of birth (required for juniors and age-based membership types), US Chess ID, FIDE ID (optional), emergency contact, and internal notes. | Must |
| FR-MEM-02 | Group people into households with a primary contact and a billing contact. Each minor is linked to one or more guardians. | Must |
| FR-MEM-03 | Administrators configure membership types (for example adult, junior, senior, family), each with a price, a term (TBD: annual, calendar-year, or rolling), and eligibility rules such as age limits. | Must |
| FR-MEM-04 | A public join flow lets a visitor choose a membership type, enter household details, accept required waivers and policies, and pay. | Must |
| FR-MEM-05 | Track each membership's status (pending, active, grace period, expired, cancelled) with start and end dates and a full history. | Must |
| FR-MEM-06 | Send renewal reminders by email a configurable number of days before expiry, and let members renew themselves online. | Must |
| FR-MEM-07 | Capture acceptance of waivers and consents (liability waiver, code of conduct, photo and media consent, privacy policy): which version, who accepted, for whom, and when. A guardian accepts on behalf of a minor. When a document changes, people are asked to accept the new version at their next renewal or sign-in. | Must |
| FR-MEM-08 | Members and guardians can view and update their own profile and household, and see their membership, payment, and attendance history. | Must |
| FR-MEM-09 | Authorized roles can search, filter, view, and edit people. Which fields are visible depends on role (see `NFR-PRV-02`). | Must |
| FR-MEM-10 | Import existing members and households from CSV, with validation, a preview, and review of likely duplicates before anything is saved. | Must |
| FR-MEM-11 | Detect likely duplicate people and let an administrator merge them, keeping all history. | Should |
| FR-MEM-12 | Authorized roles can grant a free or reduced-price membership (scholarship or fee waiver) with a recorded reason. Scholarship status is never shown publicly or to other members. | Should |
| FR-MEM-13 | Show a member's US Chess rating and US Chess membership expiry from their US Chess ID, if an approved data source is available (TBD). | Could |

### 5.3 Payments (PAY)

| ID | Requirement | Priority |
|---|---|---|
| FR-PAY-01 | Accept online card and digital-wallet payments through a hosted checkout from a third-party processor. Card data never reaches TCC-OS servers. | Must |
| FR-PAY-02 | Authorized roles can record offline payments (cash, check, other) with method, reference, and who received it. | Must |
| FR-PAY-03 | Each payment has one or more line items, and each line item links to what it pays for (membership, event registration, donation, other) and to the paying person. | Must |
| FR-PAY-04 | Email a receipt automatically for every payment. | Must |
| FR-PAY-05 | Payment status is updated from processor webhooks, processed idempotently. A payment is never marked paid only because the browser was redirected back. | Must |
| FR-PAY-06 | The Treasurer can issue full or partial refunds; refunds are sent to the processor and recorded in the audit log. | Should |
| FR-PAY-07 | Administrators can create discount codes with limits (amount or percent, dates, number of uses, applicable items). | Should |
| FR-PAY-08 | Reconcile processor payouts against recorded payments, including processing fees. | Should |
| FR-PAY-09 | Support recurring payments, such as monthly membership or monthly donations. | Could |

### 5.4 Events and attendance (EVT)

| ID | Requirement | Priority |
|---|---|---|
| FR-EVT-01 | Authorized roles create events with type (club night, casual play, class, camp, tournament, meeting, outreach), date and time, location, description, capacity, and visibility (public, members only, internal). | Must |
| FR-EVT-02 | Support recurring event series, such as a weekly club night, with exceptions for cancelled or moved dates. | Must |
| FR-EVT-03 | Provide a check-in screen that works on a phone or tablet: find a person in a few keystrokes, show their membership status and any flags (for example, waiver missing or membership expired), check them in with one tap, and quickly add a walk-in. | Must |
| FR-EVT-04 | Keep attendance records for each person and event. | Must |
| FR-EVT-05 | Collect a drop-in fee at check-in, recorded as cash or taken by card. | Should |
| FR-EVT-06 | Online registration for events, with capacity limits and a waitlist. When a spot opens, the next person is promoted and notified. | Should |
| FR-EVT-07 | Events can have fees, with different prices for members and non-members. | Should |
| FR-EVT-08 | When an event is changed or cancelled, registrants are notified automatically. | Should |
| FR-EVT-09 | Publish an iCal feed and an embeddable event list for the club website. | Should |
| FR-EVT-10 | Manage venues with notes such as access instructions and key holders. | Could |

### 5.5 Tournaments (TRN)

| ID | Requirement | Priority |
|---|---|---|
| FR-TRN-01 | TDs configure a tournament: sections (by rating, age, or grade), time control, number of rounds, rating system (US Chess, FIDE, dual, or unrated), entry fees, prizes, and assigned TDs. | Should |
| FR-TRN-02 | Players or guardians enter online: choose a section, request byes, and pay. The system checks eligibility (rating limits, age or grade, current US Chess membership where required) and flags problems for the TD. | Should |
| FR-TRN-03 | Export entrants in formats the club's pairing software can import (TBD: SwissSys, WinTD, Vega, or others). | Should |
| FR-TRN-04 | Import standings and results exported from the pairing software and publish them on the tournament page. | Should |
| FR-TRN-05 | Publish an advance entry list (name, rating, section). Guardians can choose how a minor's name appears. | Should |
| FR-TRN-06 | Track prizes awarded and paid, and flag winners who may need tax reporting. | Could |
| FR-TRN-07 | A built-in pairing engine. | Won't (for now) |

### 5.6 Classes and scholastic programs (EDU)

| ID | Requirement | Priority |
|---|---|---|
| FR-EDU-01 | Create programs and classes with sessions, level, coach, schedule, capacity, and fee. | Should |
| FR-EDU-02 | Guardians enroll their children online. | Should |
| FR-EDU-03 | Coaches see their class rosters and take attendance from a phone. | Should |
| FR-EDU-04 | Medical and allergy notes and emergency contacts are visible only to coaches assigned to that student's class, and to administrators. | Should |
| FR-EDU-05 | Track student progress against a curriculum (levels or milestones) and share it with guardians. | Could |
| FR-EDU-06 | Manage partner schools and organizations: contacts, programs run there, agreements. | Could |

### 5.7 Volunteers (VOL)

| ID | Requirement | Priority |
|---|---|---|
| FR-VOL-01 | Keep volunteer profiles: roles they can fill (check-in, coach, TD, setup), skills, and availability. | Should |
| FR-VOL-02 | Track youth-protection clearances (for example, background checks and SafeSport training required by club policy, US Chess, or partner schools) with completion and expiry dates. Remind volunteers and administrators before expiry, and warn or block assignment to youth activities when a clearance has lapsed. Only the result and dates are stored, never the background-check report itself. | Should — required before R5 programs go live |
| FR-VOL-03 | Volunteers sign up for shifts at events and get reminders. | Should |
| FR-VOL-04 | Track TD and coaching certifications with level and expiry. | Should |
| FR-VOL-05 | Log volunteer hours and produce letters confirming service hours (for example, for student community-service requirements). | Could |

### 5.8 Donations and fundraising (DON)

| ID | Requirement | Priority |
|---|---|---|
| FR-DON-01 | Accept online donations, one-time or recurring, optionally designated to a fund or campaign. | Should |
| FR-DON-02 | Send donation acknowledgments that meet IRS substantiation requirements, such as a written acknowledgment for gifts of $250 or more and a disclosure when a payment over $75 is partly for goods or services. The Treasurer approves the wording. | Should |
| FR-DON-03 | Produce annual giving statements for each donor. | Should |
| FR-DON-04 | Record in-kind donations with a description. The club doesn't assign a value; the donor does. | Should |
| FR-DON-05 | Track fundraising campaigns (goal and progress) and business sponsors (contacts, sponsorship level, benefits). | Could |
| FR-DON-06 | Track grants: funder, amount, deadlines, and reporting requirements. | Could |

### 5.9 Communications (COM)

| ID | Requirement | Priority |
|---|---|---|
| FR-COM-01 | Send transactional email: sign-in, receipts, confirmations, reminders, and notifications. | Must |
| FR-COM-02 | Members and guardians control their communication preferences. Every non-transactional email has a working unsubscribe link, following CAN-SPAM practice. | Must |
| FR-COM-03 | Authorized roles send announcements and newsletters to segments: all members, guardians of juniors, volunteers, event registrants, lapsed members. Whether to build this or integrate an existing newsletter tool is decided by ADR. | Should |
| FR-COM-04 | Administrators edit message templates without a code change. | Should |
| FR-COM-05 | Opt-in SMS reminders. | Could |

### 5.10 Finance and reporting (FIN)

| ID | Requirement | Priority |
|---|---|---|
| FR-FIN-01 | A dashboard shows active members by type, new, renewed, and lapsed members for a period, upcoming events, and revenue for a period. | Must |
| FR-FIN-02 | Authorized roles can export lists (people, memberships, payments, attendance) to CSV. Every export is recorded in the audit log. | Must |
| FR-FIN-03 | Income report by category (dues, event fees, tournament fees, donations) and period. | Should |
| FR-FIN-04 | Export transactions in a format the Treasurer's accounting software can import (TBD). | Should |
| FR-FIN-05 | Program and impact reports for grants and the board: unique participants, juniors served, attendance and program hours. | Should |
| FR-FIN-06 | Volunteers submit expense reimbursement requests with receipt images; the Treasurer approves them. | Could |
| FR-FIN-07 | A year-end report pack to support the board's annual review and the club's annual IRS filing. | Could |

### 5.11 Inventory (INV)

| ID | Requirement | Priority |
|---|---|---|
| FR-INV-01 | Catalog club equipment (boards, sets, clocks, books, banners) with quantities, condition, and storage location. | Could |
| FR-INV-02 | Check equipment out to a person or partner school with a due date, and check it back in. | Could |

### 5.12 Governance (GOV)

| ID | Requirement | Priority |
|---|---|---|
| FR-GOV-01 | Store club documents (bylaws, policies, minutes) with access controlled by role. | Could |
| FR-GOV-02 | Keep the board roster with offices and terms. | Could |
| FR-GOV-03 | Online board elections or member voting. | Won't (for now) |

### 5.13 Administration (ADM)

| ID | Requirement | Priority |
|---|---|---|
| FR-ADM-01 | Administrators configure club settings: legal name, address, EIN, logo, email sender, membership types, fees, and policy and waiver text with versions. | Must |
| FR-ADM-02 | Export all of the club's data in an open format, so the club is never locked in. | Must |
| FR-ADM-03 | Administrators can view and filter the audit log by person, record, action, and date. | Must |
| FR-ADM-04 | On request, delete or anonymize a person's data, except records the club must keep (such as financial records). | Should |

---

## 6. Non-functional requirements

### 6.1 Security (SEC)

| ID | Requirement | Priority |
|---|---|---|
| NFR-SEC-01 | Address the OWASP Top 10, and use OWASP ASVS Level 1 as the baseline security checklist. | Must |
| NFR-SEC-02 | All traffic uses TLS. Data is encrypted at rest. | Must |
| NFR-SEC-03 | Secrets live in GCP Secret Manager. No secret, credential, or real personal data is ever committed to this public repository or posted in issues or pull requests. | Must |
| NFR-SEC-04 | Service accounts have only the permissions they need. CI/CD deploys to GCP using Workload Identity Federation, with no long-lived keys. | Must |
| NFR-SEC-05 | Payment card data is handled only by the processor's hosted pages, keeping PCI scope minimal. | Must |
| NFR-SEC-06 | The repository has dependency alerts, secret scanning with push protection, and code scanning enabled. Changes to `main` require a reviewed pull request with passing checks. | Must |
| NFR-SEC-07 | Public forms (sign-in, join, donate, register) are rate-limited and protected against bots. | Should |

### 6.2 Privacy and youth protection (PRV)

| ID | Requirement | Priority |
|---|---|---|
| NFR-PRV-01 | Collect only the data needed for a stated purpose. | Must |
| NFR-PRV-02 | Sensitive fields (date of birth, medical and allergy notes, emergency contacts, clearance status, scholarship status) are visible only to roles that need them. | Must |
| NFR-PRV-03 | Follow the principles of COPPA (the US children's online privacy law) whether or not it legally applies to the club: guardians provide and manage data about children under 13, and guardian consent is recorded. Minors' full names and photos are never shown publicly without guardian consent. | Must |
| NFR-PRV-04 | Present a privacy policy and terms of use; record which version each person accepted. | Must |
| NFR-PRV-05 | Retention periods are configurable and applied automatically, per a retention policy the board approves (TBD). | Should |
| NFR-PRV-06 | Development and staging use synthetic data only. Production data is never copied to developer machines or non-production environments. | Must |
| NFR-PRV-07 | Logs contain IDs, not names, emails, or other personal data. | Must |

### 6.3 Usability and accessibility (UX)

| ID | Requirement | Priority |
|---|---|---|
| NFR-UX-01 | Meet WCAG 2.2 Level AA. | Must |
| NFR-UX-02 | Every screen works on phones and tablets. Check-in and attendance are designed for them first. | Must |
| NFR-UX-03 | A volunteer can do common tasks (check-in, look someone up, record a cash payment) without training. | Should |
| NFR-UX-04 | User-facing text is kept out of code (externalized) so the app can be translated later, for example into Spanish. | Should |

### 6.4 Performance and reliability (REL)

| ID | Requirement | Priority |
|---|---|---|
| NFR-REL-01 | At expected load (see [§10](#10-assumptions)), 95% of server responses complete in under 1 second, excluding cold starts. If cold starts slow down check-in, production keeps one instance warm. | Should |
| NFR-REL-02 | 99.5% monthly availability. Planned maintenance happens outside club hours. | Should |
| NFR-REL-03 | Daily automated database backups kept for at least 30 days, with a restore tested every quarter. Recovery point objective: 24 hours or better. Recovery time objective: one business day. | Must |
| NFR-REL-04 | Check-in keeps working through brief connectivity drops at the venue, queuing check-ins and syncing them later. | Could |

### 6.5 Cost (COST)

| ID | Requirement | Priority |
|---|---|---|
| NFR-COST-01 | Total monthly hosting cost stays under a target the board sets (TBD; working assumption: under US$50/month for staging and production combined). GCP budget alerts are configured. | Must |
| NFR-COST-02 | Prefer services that scale to zero, have free tiers, or offer non-profit pricing. | Should |

### 6.6 Maintainability and operations (OPS)

| ID | Requirement | Priority |
|---|---|---|
| NFR-OPS-01 | TypeScript in strict mode across the whole stack, with types shared between API and UI. | Must |
| NFR-OPS-02 | Automated tests run in CI. Pull requests must pass lint, type checks, and tests before merging. | Must |
| NFR-OPS-03 | A new developer can run the full app locally with one command, using synthetic seed data. | Must |
| NFR-OPS-04 | Significant technical decisions are recorded as ADRs in `docs/adr/`. | Must |
| NFR-OPS-05 | Database changes happen only through versioned migrations. | Must |
| NFR-OPS-06 | Infrastructure is defined as code, so environments are reproducible. | Must |
| NFR-OPS-07 | Separate staging and production environments. Production deploys require a manual approval. | Must |
| NFR-OPS-08 | Structured logs with request IDs. Errors and downtime alert the maintainers. | Must |
| NFR-OPS-09 | Every external account (GCP, payment processor, email provider, domain) is owned by the club, not an individual, and has at least two administrators. | Must |
| NFR-OPS-10 | Prefer portable technology (PostgreSQL, OCI containers, open data formats) where the cost of doing so is low. | Should |

---

## 7. Conceptual data model

The core entities for R0–R2. Names are conceptual; the physical schema is designed in the implementation.

```mermaid
erDiagram
    HOUSEHOLD ||--|{ PERSON : "includes"
    PERSON ||--o| USER_ACCOUNT : "signs in with"
    USER_ACCOUNT ||--o{ ROLE_ASSIGNMENT : "holds"
    PERSON ||--o{ GUARDIANSHIP : "is guardian in"
    PERSON ||--o{ GUARDIANSHIP : "is minor in"
    MEMBERSHIP_TYPE ||--o{ MEMBERSHIP : "defines"
    PERSON ||--o{ MEMBERSHIP : "holds"
    POLICY_VERSION ||--o{ CONSENT : "accepted as"
    PERSON ||--o{ CONSENT : "is subject of"
    EVENT_SERIES |o--o{ EVENT : "generates"
    EVENT ||--o{ REGISTRATION : "has"
    PERSON ||--o{ REGISTRATION : "has"
    EVENT ||--o{ ATTENDANCE : "records"
    PERSON ||--o{ ATTENDANCE : "has"
    PERSON ||--o{ PAYMENT : "pays"
    PAYMENT ||--|{ LINE_ITEM : "contains"
    LINE_ITEM }o--o| MEMBERSHIP : "pays for"
    LINE_ITEM }o--o| REGISTRATION : "pays for"
    LINE_ITEM }o--o| DONATION : "records"
    USER_ACCOUNT ||--o{ AUDIT_EVENT : "performs"
```

| Entity | Meaning |
|---|---|
| Household | A family or other group sharing contacts and billing. |
| Person | Anyone the club has a record for. A person may have no login (for example, a child). |
| User account | Sign-in identity for a person. |
| Role assignment | A role held by a user, optionally limited in scope (for example, coach of one class). |
| Guardianship | Links a guardian to a minor, with relationship and consent details. |
| Membership type / Membership | The configured product and a person's membership for one term. |
| Policy version / Consent | A specific version of a waiver or policy, and a recorded acceptance of it (who accepted, for whom, when). |
| Event series / Event | A recurring pattern and a single occurrence. |
| Registration / Attendance | Signing up for an event, and actually being there. |
| Payment / Line item | Money received, and what it was for. |
| Donation | A gift, with designation and acknowledgment status. |
| Audit event | An append-only record of a sensitive action. |

Later releases add: Tournament, Section, Entry, Result; Volunteer profile, Clearance, Shift; Program, Class, Enrollment, Progress record; Fund, Campaign, Sponsor, Grant; Asset, Checkout; Document.

---

## 8. Technical constraints and proposed architecture

### 8.1 Constraints (decided)

- Written in **TypeScript** and run on **Node.js** (current Active LTS release).
- Delivered as **container images**.
- Hosted on **Google Cloud Platform (GCP)**.
- Source code in a **public GitHub repository**.

### 8.2 Proposals (to be confirmed by ADR)

| Concern | Proposal | Why |
|---|---|---|
| Compute | Cloud Run | Runs containers, scales to zero, very little to operate |
| Database | Cloud SQL for PostgreSQL | Relational data with strong integrity; portable |
| File storage | Cloud Storage | Waiver PDFs, receipt images, documents |
| Secrets | Secret Manager | Keeps secrets out of code and images |
| Scheduled jobs | Cloud Scheduler calling the app, or Cloud Run jobs | Reminders, status changes, retention |
| Payments | Hosted checkout and webhooks (Stripe, Square, or PayPal: compare fees and non-profit pricing) | Keeps card data out of our systems |
| Email | A transactional email provider (to be compared) | Deliverability and bounce handling |
| Authentication | Managed identity service (for example, Google Identity Platform) or a TypeScript auth library | See ADR TCC-014 |
| API and web | TypeScript monorepo with a shared types package; frameworks chosen by ADR | Type safety end to end, one toolchain |
| CI/CD | GitHub Actions → Artifact Registry → Cloud Run, using Workload Identity Federation | No stored cloud keys |
| Infrastructure as code | Terraform (or OpenTofu) | Reproducible environments |
| Observability | Cloud Logging, Error Reporting, uptime checks | Built into GCP, no extra cost at our scale |

```mermaid
flowchart LR
    subgraph gcp["Google Cloud"]
        run["Cloud Run<br/>TCC-OS container"]
        sql[("Cloud SQL<br/>PostgreSQL")]
        gcs[("Cloud Storage")]
        sm["Secret Manager"]
        sched["Cloud Scheduler"]
        ar["Artifact Registry"]
        run --> sql
        run --> gcs
        run --> sm
        sched --> run
        ar --> run
    end
    users["Members, guardians,<br/>volunteers, admins<br/>(web browser)"] --> run
    run <--> pay["Payment processor<br/>(hosted checkout, webhooks)"]
    run --> mail["Email provider"]
    gha["GitHub Actions"] --> ar
```

### 8.3 Proposed repository layout

```text
tcc-os/
├── apps/
│   ├── api/            # HTTP API (Node.js, TypeScript)
│   └── web/            # Web user interface
├── packages/
│   └── shared/         # Shared types and validation schemas
├── infra/              # Terraform for GCP
├── docs/
│   ├── REQUIREMENTS.md
│   ├── BACKLOG.md
│   └── adr/            # Architecture Decision Records
└── docker-compose.yml  # Local development: database, mail catcher
```

Whether the API and web UI ship as one container or two is part of the hosting ADR (TCC-017). One container is cheaper and simpler; two scale and deploy independently.

---

## 9. Integrations

| System | Purpose | Priority | Notes |
|---|---|---|---|
| Payment processor | Online payments, refunds, payouts | Must | Hosted checkout and webhooks only |
| Email provider | Transactional and bulk email | Must | Needs club domain authentication (SPF, DKIM, DMARC) |
| Club website | Join, donate, and event links; embedded calendar | Should | Depends on the current site (TBD) |
| Calendar apps | iCal feed of public events | Should | |
| Pairing software | Entrant export and results import | Should | Formats TBD |
| Accounting software | Transaction export | Should | Product TBD |
| US Chess | Rating and membership lookup | Could | Only through a data source US Chess permits (TBD) |
| Newsletter tool | Segmented announcements | Could | Alternative to building `FR-COM-03` |
| Online chess platforms (Lichess, Chess.com) | Link members' usernames; club online events | Could | Icebox |

---

## 10. Assumptions

To be confirmed. If one turns out to be wrong, the affected requirements need review.

| ID | Assumption |
|---|---|
| A1 | The club has at most a few hundred people records, fewer than 50 people use the system at the same time, and fewer than 15 have administrative roles. |
| A2 | Developers are part-time volunteers, so simplicity beats sophistication. |
| A3 | The app launches in English only. |
| A4 | TDs keep using their current pairing software and submit rating reports themselves. |
| A5 | The club is a registered non-profit with an EIN, and its own accounts for GCP billing and payments, or it can create them. |

---

## 11. Open questions

| # | Question | Who can answer |
|---|---|---|
| Q1 | Which tools hold club data today (spreadsheets, Google Forms, payment apps, email lists, website builder)? Can we get the column layouts, without real data, to plan the import? | Board |
| Q2 | Which membership types and prices exist today? Are terms calendar-year or a rolling 12 months? Are there family memberships? | Board, Treasurer |
| Q3 | Is the club a 501(c)(3)? This determines whether donations are tax-deductible and the wording of acknowledgments. | Treasurer |
| Q4 | Which payment methods does the club accept today? Is there an existing merchant account or processor preference? | Treasurer |
| Q5 | Does the club run US Chess-rated or FIDE-rated tournaments? Which pairing software do the TDs use? | TDs |
| Q6 | Which scholastic programs, classes, or camps run today, and roughly how many juniors take part? Any school partnerships? | Board, coaches |
| Q7 | Which adults need background checks or SafeSport training? Who performs the checks, and how often must they be renewed? | Board |
| Q8 | Which waivers and policies are in use (liability, code of conduct, photo consent)? Who approves their text? | Board |
| Q9 | Does the club have a website and domain today? Should TCC-OS host the public site or link into the existing one? | Board |
| Q10 | Does the club use Google Workspace (for example, through Google for Nonprofits)? An existing newsletter tool? | Board |
| Q11 | What is the hosting budget? Is the club eligible for Google for Nonprofits or any Google Cloud credits? | Treasurer |
| Q12 | Expected scale: number of members, households, events per week, and administrators. Is assumption A1 right? | Board |
| Q13 | Do any families need the app in Spanish or another language? | Board |
| Q14 | How long should records of former members, minors, and finances be kept? | Board, Treasurer |
| Q15 | Who approves requirements and sets priorities (the product owner)? | Board |
| Q16 | Which open-source license should this repository use? **Answered: MIT.** | Maintainer |
| Q17 | Which accounting software does the Treasurer use? | Treasurer |
| Q18 | Is there a permitted way to look up US Chess ratings and membership status? | TDs |
| Q19 | Should this repository move to a GitHub organization owned by the club, in line with `NFR-OPS-09`? | Maintainer, Board |

---

## 12. Glossary

| Term | Meaning |
|---|---|
| ADR | Architecture Decision Record: a short document recording a technical decision, its context, and its consequences. |
| Bye | A round in which a player doesn't play, either requested in advance or because of an odd number of players. |
| Club night | The club's regular evening of casual or rated play. |
| FIDE | The International Chess Federation, which issues international ratings and titles. |
| Guardian | A parent or legal guardian who manages a minor's records and gives consent for them. |
| Household | A group of people, usually a family, who share contacts and billing. |
| MVP | Minimum viable product: the smallest release that delivers real value. Here, R1. |
| Pairing software | Desktop software TDs use to pair rounds and produce rating reports (for example, SwissSys, WinTD, Vega). |
| PII | Personally identifiable information. |
| RPO / RTO | Recovery point objective (how much data could be lost) and recovery time objective (how long until service is restored). |
| SafeSport | Abuse-prevention training and policies. US Chess has a SafeSport policy for adults who work with minors. |
| Scholastic | Youth chess, usually for K–12 students. |
| Section | A division of a tournament, for example by rating range or grade. |
| Swiss system | The most common tournament format: players aren't eliminated, and each round pairs players with similar scores. |
| TD | Tournament Director: a certified official who runs a tournament and submits it for rating. |
| Time control | How much time each player has, for example G/45;d5 (45 minutes each, with a 5-second delay per move). |
| US Chess | The US Chess Federation, the national governing body, which issues memberships and ratings. |

---

## 13. Document history

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-16 | First draft for review. |
| 0.2 | 2026-12-16 | Q16 answered: the repository uses the MIT license. |
