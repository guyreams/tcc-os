# TCC-OS Requirements

**Temecula Chess Club Operating System**

| | |
|---|---|
| Status | Draft for review |
| Version | 0.14 |
| Last updated | 2026-12-23 |
| Related | [Backlog](BACKLOG.md) · [Contributing](../CONTRIBUTING.md) |

---

## 1. Introduction

### 1.1 Purpose

TCC-OS is the operating system for the Temecula Chess Club, a volunteer-run non-profit. It brings the club's work into one place: members and their profiles, memberships, the club schedule and check-in, tournaments, courses, messaging, and the public website with its articles and photos. Club staff manage all of it from one admin area. Later releases add volunteers, donations, and finance.

This document says **what** the system must do and the qualities it must have. It avoids prescribing implementation, except for the constraints in [§8](#8-technical-constraints-and-proposed-architecture). Technical decisions are recorded as Architecture Decision Records (ADRs) in `docs/adr/`.

### 1.2 Current systems

| System | Today | Plan |
|---|---|---|
| Tournament software | CaissaChess, which TDs use for pairings. It has a documented REST API; see the [CaissaChess integration notes](integrations/caissachess.md). | TCC-OS sends tournaments and registrations to CaissaChess and reads pairings and results back (`FR-INT-01`). |
| US Chess | Ratings, memberships, and the TD interface for rating events. It has an API. | TCC-OS looks up players and ratings and supports rating submission (`FR-INT-02`, `FR-INT-03`). |
| Website | www.temeculachess.com, a Square Online store: memberships, classes, tournament entries, sponsorships, and donations are sold as shop products; the calendar is an embedded Google Calendar; trial-class and FIDE ID sign-ups are Google Forms | Replaced by TCC-OS's public site in R1, and the club stops using Square (`FR-CMS-04`, `FR-CMS-07`). |
| Kibitz | A free, open-source desktop chess coach and game database (macOS, Windows, and Linux) maintained by one of the club's organizers. It has no server, accounts, or web API today. See the [Kibitz integration notes](integrations/kibitz.md). | TCC-OS keeps the club's games and identities and exports them in a form Kibitz imports (`FR-GAM-03`, `FR-GAM-04`). |
| Payroll and HR | The club's RUN Powered by ADP account (ADP's small-business payroll), for paid staff | Stays the system of record for employment and pay; TCC-OS records only who is an employee (`FR-VOL-08`). |
| Membership records, payments, email lists | TBD ([Q1](#11-open-questions)) | Imported into TCC-OS in R1. |

### 1.3 How to read this document

- Each requirement has a permanent ID, such as `FR-MEM-04` (functional) or `NFR-SEC-03` (non-functional).
- Priorities use MoSCoW:
  - **Must**: required for the first release that includes the module.
  - **Should**: important; planned, but the release can ship without it.
  - **Could**: valuable if time allows.
  - **Won't (for now)**: explicitly out of scope, recorded so it isn't re-proposed without discussion.
- Releases (R0–R5) are defined in the [Backlog](BACKLOG.md#releases).
- Items marked **TBD** depend on an [open question](#11-open-questions).

### 1.4 How to change this document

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
| G7 | One public website: staff manage the schedule, tournament postings, articles, and photos in TCC-OS, and the public site shows them. |

### 2.2 Non-goals

- An online chess-playing platform. Members already use existing sites for that.
- A tournament pairing engine. TDs pair in CaissaChess, and TCC-OS exchanges data with it through its API. A possible future TD console (`FR-TRN-11` to `FR-TRN-14`) would drive CaissaChess's pairing engine from inside TCC-OS, but wouldn't replace it.
- A full double-entry accounting system. TCC-OS exports to the Treasurer's accounting software.
- Native mobile apps. The web app must work well on phones and tablets.
- Submitting FIDE rating reports. CaissaChess can't submit them, and the FIDE TD for a FIDE-rated event uses their own process (`FR-INT-10`).

---

## 3. Users and roles

A person can hold several roles; for example, a parent can also be a volunteer and a board member. Roles are additive. **Staff** means anyone with a role from Volunteer down in this table; the admin area shows each of them only what their roles allow.

| Role | Who they are | Typical tasks |
|---|---|---|
| Public visitor | Anyone, not signed in | Read the public site, view the schedule and tournament postings, join the club, register for tournaments and courses, donate |
| Member | Adult member | Manage own profile, renew, register for tournaments, courses, and events, view own history |
| Guardian | Parent or legal guardian of a junior | Everything a member can do, for their whole household; consent on behalf of minors |
| Junior | Member under 18 | Normally no login; managed by a guardian (see `FR-IAM-05`, `FR-IAM-06`) |
| Volunteer | Helps run club activities | Run check-in, see rosters for assigned events, sign up for shifts |
| Coach | Teaches courses | View course rosters, check students in, message course families, record progress |
| Tournament Director (TD) | Certified official running a tournament | Set up tournaments, manage registrations, publish postings and results; pair in CaissaChess, or in future from the TD console in TCC-OS |
| Content editor | Staff member who maintains the website | Write and publish articles, upload photos, edit website pages |
| Treasurer | Club officer responsible for finances | Payments, refunds, reconciliation, donor acknowledgments, financial reports |
| Board member | Elected director or officer | Dashboards and reports, policy and document management |
| Administrator | Trusted technical or operations lead | Configure the system, manage roles, review the audit log |

---

## 4. Scope and release plan

| Module | Summary | First release |
|---|---|---|
| Identity and access (IAM) | Sign-in, roles, guardian-managed accounts, audit log | R0 |
| People and membership (MEM) | People, profiles, households, membership types, join and renew, waivers | R1 |
| Payments (PAY) | Online and offline payments, receipts, refunds | R1 |
| Events and attendance (EVT) | Club schedule, recurring events, check-in, event registration | R1 |
| Administration (ADM) | Staff admin area, settings, data export, audit log viewer | R1 |
| Communications (COM) | Transactional email; messages and announcements to members and groups by email and SMS; feedback surveys | R1 (transactional), R4 (messaging, feedback surveys) |
| Finance and reporting (FIN) | Dashboards, exports, income reports, accounting export | R1 (basic), R5 (finance) |
| Tournaments (TRN) | Setup, registration and fees, postings, pairings, results; a TD console later | R2 (TD console: future) |
| Integrations (INT) | CaissaChess and US Chess | R2 |
| Courses (EDU) | Courses, registration, check-in, fees, progress | R1 (courses, registration, fees), R3 (check-in, rosters, discounts, refunds, progress) |
| Volunteers (VOL) | Youth-protection clearances, certifications, shifts | R1 (clearances), R3 (certifications), R5 (shifts, hours) |
| Content and website (CMS) | Articles, photo albums, testimonials, Google reviews, the public website | R1 (public site, pages staff can edit, articles, cutover from Square, asking for Google reviews), R4 (scheduled, members-only, and emailed articles, photos, testimonials, a home page that features them) |
| Games and ratings (GAM) | Club game database, linked chess identities, leaderboard, ladder, Kibitz | R2b |
| Donations (DON) | Donations, acknowledgments, giving statements | R5 |
| Inventory (INV) | Equipment catalog and check-out | R5 |
| Governance (GOV) | Club documents, board roster | R5 |

The releases are: **R0** Foundations, **R1** Membership MVP, **R2** Tournaments, **R2b** Games, ratings, and Kibitz, **R3** Courses, **R4** Communications and content, **R5** Donations, volunteers, and operations. See the [Backlog](BACKLOG.md#releases) for what each one delivers.

The **minimum viable product (R1)** is: the club stops keeping membership in spreadsheets and stops using its Square Online site. Existing members are imported, new members join and pay online, renewals are reminded and paid online (monthly with a saved card, if the member chooses), families sign up and pay for classes online, staff set the club schedule, and volunteers check people in at club night and see who is current. www.temeculachess.com moves to TCC-OS's public site (home, schedule, classes, join, policies, articles, and pages volunteers edit themselves), and the Square store closes once everything sold there has a new home. Until R2 and R5, tournament entries are taken as paid event sign-ups in TCC-OS, and donations, sponsorships, and the club's small range of merchandise through Stripe payment links. The club agreed that the first version must present the website and settle who is signed up for which class, and decided on 2026-12-17 to stop using Square in R1. On 2026-12-18 it decided that volunteers edit site pages from R1, so they can supply the content that can't be moved from the current site. On 2026-12-23 it moved basic articles into R1, so the club can post announcements and event reports from launch.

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
| FR-MEM-03 | Administrators configure membership types (for example adult, junior, senior, family), each with a price, a term of 12 months from the membership's start date (rolling, Q2), and eligibility rules such as age limits. | Must |
| FR-MEM-04 | A public join flow lets a visitor choose a membership type, enter household details, accept required waivers and policies, and pay. | Must |
| FR-MEM-05 | Track each membership's status (pending, active, grace period, expired, cancelled) with start and end dates and a full history. | Must |
| FR-MEM-06 | Send renewal reminders by email a configurable number of days before expiry, and let members renew themselves online. | Must |
| FR-MEM-07 | Capture acceptance of waivers and consents (liability waiver, code of conduct, photo and media consent, privacy policy): which version, who accepted, for whom, and when. A guardian accepts on behalf of a minor. When a document changes, people are asked to accept the new version at their next renewal or sign-in. | Must |
| FR-MEM-08 | Members and guardians can view and update their own profile and household, and see their membership, payment, and attendance history. | Must |
| FR-MEM-09 | Authorized roles can search, filter, view, and edit people. Which fields are visible depends on role (see `NFR-PRV-02`). | Must |
| FR-MEM-10 | Import existing members and households from CSV, with validation, a preview, and review of likely duplicates before anything is saved. | Must |
| FR-MEM-11 | Detect likely duplicate people and let an administrator merge them, keeping all history. | Should |
| FR-MEM-12 | Authorized roles can grant a free or reduced-price membership (scholarship or fee waiver) with a recorded reason. Scholarship status is never shown publicly or to other members. | Should |
| FR-MEM-13 | Show a member's US Chess ID, ratings, and US Chess membership expiry on their profile, kept current through the US Chess integration (`FR-INT-02`). Flag expired US Chess memberships to the member and to TDs. | Should |
| FR-MEM-14 | Members can add a profile photo and choose what other members can see. Usernames on chess sites moved to `FR-MEM-15`. | Could |
| FR-MEM-15 | Linked chess identities on every profile: US Chess ID, FIDE ID, Chess.com, Lichess, Kibitz, and any other chess site (a label plus a handle or link). Ratings are shown where a source provides them. A guardian controls what is shown for a minor. | Should |
| FR-MEM-16 | First-visit path: a first visit is free and needs no account and no booking. Anyone can come to open play, or to a first lesson of a class (decided 2026-12-21). A visitor can say they're coming with a short form, without an account or payment, or just come; staff record the guest visit at check-in. Staff see trial and guest visits on the person's record, and the system prompts the visitor to join afterwards. Replaces today's Google Form. | Should |
| FR-MEM-17 | A family can apply for a scholarship or fee waiver through a private form; authorized roles review it and grant it under `FR-MEM-12`. | Could |

### 5.3 Payments (PAY)

| ID | Requirement | Priority |
|---|---|---|
| FR-PAY-01 | Accept online card and digital-wallet payments through a hosted checkout from a third-party processor. Card data never reaches TCC-OS servers. | Must |
| FR-PAY-02 | Authorized roles can record offline payments (cash, check, other) with method, reference, and who received it. | Must |
| FR-PAY-03 | Each payment has one or more line items, and each line item links to what it pays for (membership, tournament entry, course, event registration, donation, other) and to the paying person. | Must |
| FR-PAY-04 | Email a receipt automatically for every payment. | Must |
| FR-PAY-05 | Payment status is updated from processor webhooks, processed idempotently. A payment is never marked paid only because the browser was redirected back. | Must |
| FR-PAY-06 | The Treasurer can issue full or partial refunds; refunds are sent to the processor and recorded in the audit log. | Should |
| FR-PAY-07 | Administrators can create discount codes with limits (amount or percent, dates, number of uses, applicable items). | Should |
| FR-PAY-08 | Reconcile processor payouts against recorded payments, including processing fees. | Should |
| FR-PAY-09 | Support recurring payments, such as monthly membership or monthly donations, with the card saved at the processor (never in TCC-OS). | Should |
| FR-PAY-10 | Sell a small range of club merchandise in TCC-OS: items with a price, options such as size, and stock, paid through hosted checkout; staff see orders and mark them handed over. Until this is built, each item is sold through a Stripe payment link from a site page (Q28). | Could |

### 5.4 Events and attendance (EVT)

| ID | Requirement | Priority |
|---|---|---|
| FR-EVT-01 | Staff set the club schedule by creating events with type (club night, casual play, course session, camp, tournament, lecture, simul, social, meeting, outreach), date and time, location, description, capacity, and visibility (public, members only, internal). The schedule is shown as a calendar and a list. | Must |
| FR-EVT-02 | Support recurring event series, such as a weekly club night, with exceptions for cancelled or moved dates. | Must |
| FR-EVT-03 | Provide a check-in screen that works on a phone or tablet: find a person in a few keystrokes, show their membership status and any flags (for example, waiver missing or membership expired), check them in with one tap, and quickly add a walk-in. | Must |
| FR-EVT-04 | Keep attendance records for each person and event. | Must |
| FR-EVT-05 | Collect a drop-in fee at check-in, recorded as cash or taken by card. | Should |
| FR-EVT-06 | Online registration for events, with capacity limits and a waitlist. When a spot opens, the next person is promoted and notified. | Should |
| FR-EVT-07 | Events can have fees, with different prices for members and non-members. | Should |
| FR-EVT-08 | When an event is changed or cancelled, registrants are notified automatically. | Should |
| FR-EVT-09 | Publish an iCal feed of the public schedule. | Should |
| FR-EVT-10 | Manage venues with notes such as access instructions and key holders. | Could |
| FR-EVT-11 | Events carry audience tags (kids, adults, beginners, women and girls, all), and the public schedule can be filtered by them. | Should |
| FR-EVT-12 | Guardian check-in: a parent or guardian checks a minor in themselves, by scanning a QR code at the door or on a wall tablet, and the record shows who dropped the child off and when. Check-in is enough: there is no sign-out at pick-up (decided 2026-12-21). | Should |

### 5.5 Tournaments (TRN)

| ID | Requirement | Priority |
|---|---|---|
| FR-TRN-01 | TDs and staff set up a tournament: sections (by rating, age, or grade), time control, number of rounds, rating system (US Chess, FIDE, dual, or unrated), entry fees, prizes, registration deadline, and assigned TDs. The tournament is created in CaissaChess, or linked to an existing CaissaChess event, so nothing is entered twice (`FR-INT-01`). | Must |
| FR-TRN-02 | Players or guardians register online: choose a section, request byes, and pay the entry fee (with early, late, member, and non-member rates). The system checks eligibility (rating limits, age or grade, and current US Chess membership through `FR-INT-02`) and flags problems for the TD. | Must |
| FR-TRN-03 | Registrations, withdrawals, and bye requests reach CaissaChess automatically (`FR-INT-01`). A CSV export of entrants is available as a fallback. | Must |
| FR-TRN-04 | Final standings and results come from CaissaChess and are published on the tournament page and on players' profiles. | Must |
| FR-TRN-05 | Publish an advance entry list (name, rating, section). Guardians can choose how a minor's name appears. | Should |
| FR-TRN-06 | Track prizes awarded and paid, and flag winners who may need tax reporting. | Could |
| FR-TRN-07 | A built-in pairing engine. | Won't (for now) |
| FR-TRN-08 | Tournament postings: each tournament has a public page with an announcement as detailed as players want (Q23): dates, venue with directions and parking, sections, time control, number of rounds and round times, bye policy, entry fees by deadline and membership, prizes, rating system, required memberships, registration deadline and on-site registration times, TD, organizer contact, and any special rules. Postings are listed on the schedule and the tournaments page. Staff publish, update, and unpublish postings. | Must |
| FR-TRN-09 | During a tournament, each round's pairings and standings are posted from CaissaChess and are readable on a phone. | Should |
| FR-TRN-10 | Publish the tournament to US Chess as a Tournament Life Announcement (TLA), if the US Chess API supports it (TBD). | Could |
| FR-TRN-11 | **Future.** TD console: TDs run a tournament entirely from TCC-OS, without a separate tool. It covers check-in, late entries, byes, and withdrawals for the tournaments they're assigned to. Every action is recorded in the audit log under the TD's name. | Could |
| FR-TRN-12 | **Future.** Pair rounds from the TD console using CaissaChess's pairing engine: preview draft pairings, adjust them (move boards, swap players, substitute, force byes), confirm them, and roll a round back. | Could |
| FR-TRN-13 | **Future.** Enter and correct results from the TD console (including forfeits, split scores, and double-round formats), and view standings with tiebreaks. | Could |
| FR-TRN-14 | **Future.** Calculate and publish prizes, send round notifications, and download rating-report files from the TD console. | Could |

### 5.6 Courses (EDU)

| ID | Requirement | Priority |
|---|---|---|
| FR-EDU-01 | Staff create courses: title, description, level, coach, location, age or grade range, capacity, and a schedule of sessions. Course sessions appear on the club schedule. | Must |
| FR-EDU-02 | Members and guardians register online for a course and pay, with a waitlist when the course is full. | Must |
| FR-EDU-03 | Course check-in: coaches or staff check students in for each session from a phone or tablet, see who is missing, and add a drop-in student. Attendance is kept for each student. | Must |
| FR-EDU-04 | Medical and allergy notes and emergency contacts are visible only to coaches assigned to that student's course, and to administrators. | Must |
| FR-EDU-05 | Track student progress against a curriculum (levels or milestones) and share it with guardians. | Could |
| FR-EDU-06 | **Future.** Manage partner schools and organizations: contacts, courses run there, agreements. School club programs are a distant ambition (Q29). | Could |
| FR-EDU-07 | Course fees: a price for the whole course, an optional per-session (drop-in) price, and member and non-member rates. | Must |
| FR-EDU-08 | Sibling and multi-course discounts, and scholarships or fee waivers for courses (as in `FR-MEM-12`). | Should |
| FR-EDU-09 | Staff configure the refund or credit policy for withdrawals and cancelled sessions (TBD). | Should |
| FR-EDU-10 | Private lessons: a public coach directory (with each coach's consent), a lesson request or booking, and payment. | Could |

### 5.7 Volunteers (VOL)

| ID | Requirement | Priority |
|---|---|---|
| FR-VOL-01 | Keep volunteer profiles: roles they can fill (check-in, coach, TD, setup), skills, and availability. | Must |
| FR-VOL-02 | Track youth-protection clearances (for example, background checks, mandated-reporter training, and SafeSport training required by law, club policy, US Chess, or partner schools) with completion and expiry dates. Remind volunteers and administrators before expiry, and warn or block assignment to youth activities when a clearance has lapsed. Only the result and dates are stored, never the background-check report itself. This must be live before courses for minors open in TCC-OS. | Must |
| FR-VOL-03 | Volunteers sign up for shifts at events and get reminders. | Should |
| FR-VOL-04 | Track TD and coaching certifications with level and expiry, reading TD certification from US Chess where available (`FR-INT-02`). | Should |
| FR-VOL-05 | Log volunteer hours and produce letters confirming service hours (for example, for student community-service requirements). | Could |
| FR-VOL-06 | Every TD, coach (instructor), and volunteer needs a passed background check (decided 2026-12-23). When someone creates a TD, coach, or volunteer profile, or is given one of those roles, it stays pending until their onboarding checklist is complete (`FR-VOL-07`): a passed background check, completed mandated-reporter training, and a current CalVECHS waiver. While it is pending, the person gets none of the role's permissions: they can't be assigned to an event, course, or tournament, check anyone in, or see rosters or minors' information. Only designated board members record and see check results, and only the result, date, and expiry are stored. People already in these roles when TCC-OS launches start as pending and must be cleared by a deadline the board sets. Checks follow California's law for youth service organizations (AB 506, Business and Professions Code § 18975), which also requires mandated-reporter training and a written child abuse prevention policy (`FR-CMS-10`). | Must |
| FR-VOL-07 | Onboarding checklist for every TD, coach, and volunteer, following the club's governance process (decided 2026-12-23): (1) a signed CalVECHS waiver agreement (DOJ form BCIA 9018), renewed every year; (2) fingerprints taken by Certifix Live Scan on the CalVECHS request form (BCIA 8016VECHS), as an employee or a volunteer (`FR-VOL-08`), with the date recorded; (3) the result of the California DOJ's CalVECHS check, recorded by a designated board member; (4) a dated certificate of California's mandated-reporter training (the Department of Social Services' online course, or an equivalent). The person sees what they still need to do, and staff see each person's progress. A subsequent arrest notification from DOJ suspends the person's roles until a designated board member reviews it. TCC-OS sends nothing to Certifix or DOJ: people and the board use those services directly, and TCC-OS records the outcome. | Must |
| FR-VOL-08 | Paid staff are employees in the club's ADP account (RUN Powered by ADP, decided 2026-12-23), which stays the system of record for employment, pay, and tax records. TCC-OS records only whether a TD, coach, or volunteer is an employee, and their ADP employee ID; the onboarding checklist uses this to choose the CalVECHS applicant type. TCC-OS never stores pay, tax, bank, or Social Security information. Staff enter employee status by hand: ADP API Central, which would let TCC-OS read it, is not offered for RUN, and RUN's APIs are available only through the ADP Marketplace partner program. | Must |

### 5.8 Donations and fundraising (DON)

| ID | Requirement | Priority |
|---|---|---|
| FR-DON-01 | Accept online donations, one-time or recurring, optionally designated to a fund or campaign. | Should |
| FR-DON-02 | Send donation acknowledgments that meet IRS substantiation requirements, such as a written acknowledgment for gifts of $250 or more and a disclosure when a payment over $75 is partly for goods or services. The Treasurer approves the wording. | Should |
| FR-DON-03 | Produce annual giving statements for each donor. | Should |
| FR-DON-04 | Record in-kind donations with a description. The club doesn't assign a value; the donor does. | Should |
| FR-DON-05 | Track fundraising campaigns (goal and progress) and business sponsors (contacts, sponsorship level, benefits). | Could |
| FR-DON-06 | Track grants: funder, amount, deadlines, and reporting requirements. | Could |
| FR-DON-07 | "Sponsor a student": a donor funds a membership, course, or entry fee for a scholarship recipient, who is never identified to the donor. | Could |

### 5.9 Communications (COM)

| ID | Requirement | Priority |
|---|---|---|
| FR-COM-01 | Send transactional email: sign-in, receipts, confirmations, reminders, and notifications. | Must |
| FR-COM-02 | Members and guardians control their communication preferences. Every non-transactional email has a working unsubscribe link, following CAN-SPAM practice. Texts go only to people who opted in, and they can opt out at any time (for example, by replying STOP). | Must |
| FR-COM-03 | Authorized roles send announcements and newsletters, by email and by SMS to people who opted in, to segments: all members, guardians of juniors, volunteers, event registrants, lapsed members. Whether to build this or integrate an existing newsletter tool is decided by ADR. | Must |
| FR-COM-04 | Administrators edit message templates without a code change. | Should |
| FR-COM-05 | Opt-in SMS: reminders, announcements, and messages by text, through an SMS provider chosen by ADR. Each person's opt-in and opt-out is recorded. | Should |
| FR-COM-06 | Staff message an individual, a household, or a group taken from the app (for example, a course's families or a tournament's players) from the admin area, by email or SMS. Each message is logged on the recipients' records. | Must |
| FR-COM-07 | **Future.** Members see announcements and messages in the app when they sign in, as well as by email. Not planned for now: messages go by email and SMS (Q25). | Could |
| FR-COM-08 | Feedback surveys: after a first visit, at the end of a course, and after a tournament, TCC-OS sends a short survey (a rating from 1 to 5 and a comment). For a minor, it goes to the guardian. Staff see the results by course, coach, and event, and coaches see the feedback on their own courses. Answers stay private: one is published only if its author also submits it as a testimonial (`FR-CMS-12`). A survey answer never decides whether someone is asked for a Google review (`FR-CMS-11`). | Should |

### 5.10 Finance and reporting (FIN)

| ID | Requirement | Priority |
|---|---|---|
| FR-FIN-01 | A dashboard shows active members by type, new, renewed, and lapsed members for a period, upcoming events, and revenue for a period. | Must |
| FR-FIN-02 | Authorized roles can export lists (people, memberships, payments, attendance) to CSV. Every export is recorded in the audit log. | Must |
| FR-FIN-03 | Income report by category (dues, tournament entries, course fees, event fees, donations) and period. | Should |
| FR-FIN-04 | Export transactions in a format the Treasurer's accounting software can import (TBD). | Should |
| FR-FIN-05 | Program and impact reports for grants and the board: unique participants, juniors served, attendance and course hours. | Should |
| FR-FIN-06 | Volunteers submit expense reimbursement requests with receipt images; the Treasurer approves them. | Could |
| FR-FIN-07 | A year-end report pack to support the board's annual review and the club's annual IRS filing. | Could |
| FR-FIN-08 | Marketing numbers: where new sign-ups came from, and how many trial and guest visitors became members. | Could |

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
| FR-ADM-05 | Staff manage every module from one admin area: people, memberships, schedule, check-in, tournaments, courses, messaging, content, and settings. Each person sees only what their roles allow. | Must |

### 5.14 Content and website (CMS)

| ID | Requirement | Priority |
|---|---|---|
| FR-CMS-01 | Staff write, edit, schedule, publish, and unpublish articles, with formatted text, images, author, publish date, and categories. Articles move from draft to published. The site has an articles page, listed by category, and a page for each article. The starting categories are Announcements, Results and event reports, Why chess (the benefits of chess, and tips for parents and beginners), and Club news; editors can add more. A results or event report can link to its event or tournament and its photo album, and an announcement can be pinned to the top of the home page. Basic articles are in R1 (decided 2026-12-23): writing and publishing, categories, images, the articles pages, and pinning; scheduling ahead is in R4. Until the consent check (`FR-CMS-03`) is built, the editor confirms before publishing that everyone shown in an article's photos has media consent, and that a minor appears only with guardian consent. | Must |
| FR-CMS-02 | Staff create photo albums, upload many photos at once (including from a phone), add captions, and link an album to an event, tournament, or course. Photos are resized automatically for fast pages. | Must |
| FR-CMS-03 | Before photos are published, in albums or in articles, the system checks media consent. Staff tag or confirm who is shown; photos of anyone without media consent (`FR-MEM-07`) are kept out of public view; and minors' names are never shown with photos without guardian consent. If consent is withdrawn, the affected photos are unpublished. | Must |
| FR-CMS-04 | TCC-OS serves the club's public website: a home page (upcoming events, latest articles, featured photos), and schedule, tournaments, courses, articles, photos, join, about, and contact pages. Staff edit page text and images without code changes. | Must |
| FR-CMS-05 | Each article, album, and page can be public or members-only. | Should |
| FR-CMS-06 | Pages have titles, descriptions, and social-sharing images; the site has a sitemap and readable URLs. | Should |
| FR-CMS-07 | Cut over from www.temeculachess.com: migrate the content that can be moved (volunteers add the rest through the page editing in `FR-CMS-04`, Q20), redirect old URLs to their new pages, and move the domain with a tested rollback plan. The Square Online store closes at cutover, once each product sold there has a home in TCC-OS or a planned interim. | Must |
| FR-CMS-08 | A contact form with spam protection sends messages to the club's inbox. | Could |
| FR-CMS-09 | Members submit photos for staff to approve before publishing. | Could |
| FR-CMS-10 | A public page with the club's code of conduct, safe play and youth-protection policy, and privacy policy, plus a private form for raising a concern that reaches the designated board members only. | Should |
| FR-CMS-11 | Ask for Google reviews: the public site links to the review page of the club's Google Business Profile, and the follow-up emails after a first visit, a course, or a tournament carry the same link. Everyone gets the same request, as Google's review policies require: it is never limited to people who gave good feedback, never offers a reward (such as a discount, a free class, or a raffle entry), and never asks for particular content, such as naming a coach. Staff reply to reviews in Google Business Profile, not in TCC-OS (Q31). | Should |
| FR-CMS-12 | Testimonials: members and families submit a testimonial through a form on the site or a link in a follow-up email. Each one records the author's permission to publish it and how their name appears (for example, a full name, a first name and last initial, or "parent of a student"). A testimonial from or about a minor needs guardian consent and shows a first name at most. Staff approve each one before it is published, and may shorten it without changing its meaning. Published testimonials appear on the home, classes, and join pages. An author can withdraw permission, which unpublishes the testimonial. A testimonial from someone connected to the club, such as a coach, volunteer, or board member, says so. Follow the principles of the FTC's rules on reviews and testimonials, whether or not they legally apply to the club. Until this is built, staff can add a few testimonials as page text (`FR-CMS-04`), with each author's written permission. | Should |
| FR-CMS-13 | Show the club's Google rating on the site: the star rating, the number of reviews, and a few recent reviews, fetched from Google's Places API with the attribution Google requires (each reviewer's name next to their review, and Google credited). Review text is not stored beyond what Google's terms allow. A plain link to the club's Google reviews is enough if this isn't built. | Could |
| FR-CMS-14 | Staff email an article to members or a segment (`FR-COM-03`), with a link back to it on the site. | Should |

### 5.15 Integrations (INT)

What TCC-OS can do with CaissaChess and US Chess depends on what their APIs allow. Research items in the backlog confirm this before anything is built.

| ID | Requirement | Priority |
|---|---|---|
| FR-INT-01 | CaissaChess: through its REST API, create or link tournaments and sections; send registrations, withdrawals, and byes; and read pairings, standings, and final results. | Must |
| FR-INT-02 | Look up a player by US Chess ID or name to get their name, ratings, and US Chess membership expiry, and refresh this data on a schedule. CaissaChess's player lookup provides all of these. TD certification comes from the US Chess API (`FR-VOL-04`). | Must |
| FR-INT-03 | US Chess: take the rating-report files CaissaChess produces and submit them through the US Chess API, if it allows this; read back rated results and rating changes after an event is rated. Otherwise TDs keep submitting through US Chess. | Should |
| FR-INT-04 | US Chess: sell new and renewed US Chess memberships during tournament registration, as a US Chess affiliate, and pass them to US Chess. | Could |
| FR-INT-05 | Integrations are reliable. Calls are retried safely (idempotently), every sync is logged, staff can see each tournament's sync status and errors and retry them, and an integration failure never loses a paid registration. | Must |
| FR-INT-06 | Each kind of data has one system of record: TCC-OS for people, registrations, and payments; CaissaChess for pairings and results; US Chess for ratings and US Chess memberships; ADP for employment and pay (`FR-VOL-08`). Conflicts are shown to staff, never silently overwritten. | Must |
| FR-INT-07 | Development and testing never touch real tournaments or the club's live US Chess data. CaissaChess has no sandbox, so tests use a separate CaissaChess test account if one is available, or unpublished test tournaments that are deleted afterwards. | Should |
| FR-INT-08 | Keep CaissaChess's club member list in step with active TCC-OS memberships (one way, from TCC-OS), so TDs can see who is a club member. | Should |
| FR-INT-09 | If TCC-OS changes pairings or results (`FR-TRN-12`, `FR-TRN-13`), it first re-reads the current state from CaissaChess, and stops with a clear message if the data changed in CaissaChess in the meantime. | Could |
| FR-INT-10 | Produce or submit FIDE rating reports for FIDE-rated events. CaissaChess can't submit them, and the event's FIDE TD uses their own process. | Won't (for now) |

### 5.16 Games and ratings (GAM)

How TCC-OS works with Kibitz is described in the [Kibitz integration notes](integrations/kibitz.md).

| ID | Requirement | Priority |
|---|---|---|
| FR-GAM-01 | Members submit their games (PGN upload or paste) and link each to a club event, round, and opponent. A guardian submits for a minor. | Should |
| FR-GAM-02 | A club game database holds games from club events: searchable by player, event, and opening, with head-to-head records between members. Who can see a minor's games follows guardian consent. | Should |
| FR-GAM-03 | Export games as PGN, per member and per event, with standard tags (Event, Site, Date, Round, White, Black, Result, WhiteElo, BlackElo, WhiteFideId, BlackFideId) so Kibitz and other databases import them cleanly. | Should |
| FR-GAM-04 | Export an identity map: for each consenting member, their name forms and linked handles (`FR-MEM-15`) as one group, so Kibitz treats a member's over-the-board and online games as one player. | Should |
| FR-GAM-05 | Kibitz analysis for members: a submitted game comes back annotated, or with a player profile or prep sheet, produced by running Kibitz as a separate process, and the member gets a link to view it. | Could |
| FR-GAM-06 | A club leaderboard combining US Chess and online ratings, with rating gains, most active players, and an honor roll of club champions. Minors appear only as their guardian allows. | Should |
| FR-GAM-07 | A challenge ladder: members challenge players above them, with a configurable limit on challenges per month. | Could |
| FR-GAM-08 | With a member's consent, pull their recent games from Chess.com and Lichess using their linked handles. | Could |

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
| NFR-SEC-07 | Public forms (sign-in, join, register, donate, contact) are rate-limited and protected against bots. | Should |
| NFR-SEC-08 | Credentials for external services (payment processor, email, CaissaChess, US Chess) have the least access each integration needs, and are rotated if exposed. | Must |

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
| NFR-PRV-08 | Location data (GPS and other EXIF metadata) is removed from uploaded photos. | Must |
| NFR-PRV-09 | The privacy policy names every service that receives members' data (payment processor, email provider, CaissaChess, US Chess), and TCC-OS sends each one only the fields it needs. | Must |

### 6.3 Usability and accessibility (UX)

| ID | Requirement | Priority |
|---|---|---|
| NFR-UX-01 | Meet WCAG 2.2 Level AA. | Must |
| NFR-UX-02 | Every screen works on phones and tablets. Check-in and attendance are designed for them first. | Must |
| NFR-UX-03 | A volunteer can do common tasks (check-in, look someone up, record a cash payment) without training. | Should |
| NFR-UX-04 | User-facing text is kept out of code (externalized) so the app can be translated later, for example into Spanish. | Should |
| NFR-UX-05 | Public pages meet Google's Core Web Vitals "good" thresholds on mobile. | Should |

### 6.4 Performance and reliability (REL)

| ID | Requirement | Priority |
|---|---|---|
| NFR-REL-01 | At expected load (see [§10](#10-assumptions)), 95% of server responses complete in under 1 second, excluding cold starts. If cold starts slow down check-in or public pages, production keeps one instance warm. | Should |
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
| NFR-OPS-09 | Every external account (GCP, payment processor, email provider, domain, CaissaChess, US Chess) is owned by the club, not an individual, and has at least two administrators. | Must |
| NFR-OPS-10 | Prefer portable technology (PostgreSQL, OCI containers, open data formats) where the cost of doing so is low. | Should |
| NFR-OPS-11 | The HTTP API is documented (for example with OpenAPI) from the first release, so other club software such as Kibitz can integrate with it. | Should |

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
| Role assignment | A role held by a user, optionally limited in scope (for example, coach of one course). |
| Guardianship | Links a guardian to a minor, with relationship and consent details. |
| Membership type / Membership | The configured product and a person's membership for one term. |
| Policy version / Consent | A specific version of a waiver or policy, and a recorded acceptance of it (who accepted, for whom, when). |
| Event series / Event | A recurring pattern and a single occurrence. |
| Registration / Attendance | Signing up for an event, and actually being there. |
| Payment / Line item | Money received, and what it was for. |
| Donation | A gift, with designation and acknowledgment status. |
| Audit event | An append-only record of a sensitive action. |

Other modules add: Tournament, Section, Entry, Pairing, Result, External reference (CaissaChess and US Chess IDs), Sync log; Chess identity, Game; Course, Session, Enrollment, Progress record; Article, Album, Photo, Photo tag, Page, Redirect, Testimonial; Survey, Survey response; Volunteer profile, Clearance, Shift; Fund, Campaign, Sponsor, Grant; Asset, Checkout; Document.

---

## 8. Technical constraints and proposed architecture

### 8.1 Constraints (decided)

- Written in **TypeScript** and run on **Node.js** (current Active LTS release).
- Delivered as **container images**.
- Hosted on **Google Cloud Platform (GCP)**.
- Source code in a **public GitHub repository**.
- Integrates with **CaissaChess** and **US Chess** through their APIs.

### 8.2 Proposals (to be confirmed by ADR)

| Concern | Proposal | Why |
|---|---|---|
| Compute | Cloud Run | Runs containers, scales to zero, very little to operate |
| Database | Cloud SQL for PostgreSQL | Relational data with strong integrity; portable |
| File storage | Cloud Storage | Photos, waiver PDFs, receipt images, documents |
| Image delivery | Resized image variants served through Cloud CDN | Fast photo pages at low cost |
| Content management | Built into TCC-OS, or a headless CMS (ADR TCC-190) | Staff post articles and photos and edit pages |
| Secrets | Secret Manager | Keeps secrets out of code and images |
| Scheduled jobs | Cloud Scheduler calling the app, or Cloud Run jobs | Reminders, status changes, integration syncs, retention |
| Payments | Stripe hosted checkout and webhooks (chosen 2026-12-17; ADR TCC-015 records fees and non-profit pricing) | Keeps card data out of our systems |
| Email | A transactional email provider (to be compared) | Deliverability and bounce handling |
| Authentication | Managed identity service (for example, Google Identity Platform) or a TypeScript auth library | See ADR TCC-014 |
| API and web | TypeScript monorepo with a shared types package; frameworks chosen by ADR | Type safety end to end, one toolchain |
| Integrations | A client module per external API, with a sync log and retries (ADR TCC-177) | `FR-INT-05`, `FR-INT-06` |
| CI/CD | GitHub Actions → Artifact Registry → Cloud Run, using Workload Identity Federation | No stored cloud keys |
| Infrastructure as code | Terraform (or OpenTofu) | Reproducible environments |
| Observability | Cloud Logging, Error Reporting, uptime checks | Built into GCP, no extra cost at our scale |

```mermaid
flowchart LR
    subgraph gcp["Google Cloud"]
        run["Cloud Run<br/>TCC-OS container"]
        sql[("Cloud SQL<br/>PostgreSQL")]
        gcs[("Cloud Storage<br/>photos, documents")]
        cdn["Cloud CDN"]
        sm["Secret Manager"]
        sched["Cloud Scheduler"]
        ar["Artifact Registry"]
        run --> sql
        run --> gcs
        cdn --> gcs
        run --> sm
        sched --> run
        ar --> run
    end
    users["Public visitors, members,<br/>guardians, staff<br/>(web browser)"] --> run
    users --> cdn
    run <--> caissa["CaissaChess API"]
    run <--> usc["US Chess API"]
    run <--> pay["Stripe<br/>(hosted checkout, webhooks)"]
    run --> mail["Email provider"]
    gha["GitHub Actions"] --> ar
```

### 8.3 Proposed repository layout

```text
tcc-os/
├── apps/
│   ├── api/            # HTTP API (Node.js, TypeScript)
│   └── web/            # Public website and staff admin area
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
| CaissaChess | Create or link tournaments; send registrations; read pairings, standings, and results; sync the club member list | Must | REST API with bearer tokens, 120 requests per minute, no webhooks or sandbox. See the [integration notes](integrations/caissachess.md); test access TBD (Q21) |
| US Chess | Player, rating, and membership lookups; rating reports; rated results | Must | API for the TD interface. API key, terms, and test access TBD (Q22) |
| Payment processor (Stripe) | Online payments, refunds, payouts | Must | Hosted checkout and webhooks only. Chosen 2026-12-17 (ADR TCC-015); replaces Square |
| Email provider | Transactional email, messages, announcements | Must | Chosen by ADR TCC-016 (for example SendGrid). Needs club domain authentication (SPF, DKIM, DMARC) |
| Current website (www.temeculachess.com) | Content migration and redirects at cutover | Must | A Square Online store. Replaced by TCC-OS in R1, when the club stops using Square (Q20, Q28) |
| Calendar apps | iCal feed of the public schedule | Should | |
| Google Business Profile | The club's listing on Google Search and Maps: a review link on the site and in follow-up emails, and optionally the rating and a few reviews on the site | Should | `FR-CMS-11`. Showing reviews (`FR-CMS-13`) uses the Places API, with Google's attribution and no long-term storage of review text. Staff reply to reviews in Google Business Profile itself; Google's API for reading and replying to reviews needs an approved access request and isn't planned. Google's policies bar a business's owners and staff from reviewing it, so board members and the volunteers who run the club don't review it. Needs a verified profile (Q31) |
| Accounting software | Transaction export | Should | Product TBD |
| Newsletter tool | Segmented announcements | Could | Alternative to building `FR-COM-03` (ADR TCC-016) |
| SMS provider | Opt-in texts: reminders, announcements, and messages | Should | `FR-COM-05`. Chosen with the email provider by ADR TCC-016. US carriers require business texting to be registered (A2P 10DLC or toll-free verification) |
| Online chess platforms (Lichess, Chess.com) | Linked handles on member profiles; with consent, members' recent games | Should | `FR-MEM-15`; game import (`FR-GAM-08`) is a Could |
| Kibitz | Club games and an identity map, exported as files Kibitz imports | Should | `FR-GAM-03`, `FR-GAM-04`. Running Kibitz on a server (`FR-GAM-05`) is open question Q30. See the [integration notes](integrations/kibitz.md) |
| California DOJ CalVECHS | Criminal history checks for employees and volunteers who work with children | Must | The club enrolls as a qualified entity. Designated board members receive results and record the outcome in TCC-OS (`FR-VOL-07`); no system integration. Enrollment deadline for entities already running checks under Penal Code § 11105.3: January 1, 2027 (Q7) |
| Certifix | Live Scan fingerprinting for CalVECHS checks | Must | People book and attend Live Scan with the CalVECHS request form; TCC-OS records the date. No system integration |
| Mandated-reporter training | California's training for staff and volunteers of youth organizations (AB 506) | Must | The Department of Social Services' online course, or an equivalent; people upload their certificate (`FR-VOL-07`) |
| ADP | Employment, pay, and tax records for paid staff | Must | The club uses RUN Powered by ADP (decided 2026-12-23), which stays the system of record (`FR-VOL-08`). TCC-OS stores only employee status and ID, entered by hand: ADP API Central is not offered for RUN, and RUN's APIs are available only through the ADP Marketplace partner program |

---

## 10. Assumptions

To be confirmed. If one turns out to be wrong, the affected requirements need review.

| ID | Assumption |
|---|---|
| A1 | The club has at most a few hundred people records, fewer than 50 people use the system at the same time, and fewer than 15 have administrative roles. |
| A2 | Developers are part-time volunteers, so simplicity beats sophistication. |
| A3 | The app launches in English only (confirmed, Q13). |
| A4 | TDs keep pairing tournaments in CaissaChess. Rating reports go to US Chess through CaissaChess or the US Chess integration, whichever the TDs prefer. |
| A5 | The club is a registered 501(c)(3) non-profit (Q3) with an EIN, and its own accounts for GCP billing and payments, or it can create them. |
| A6 | CaissaChess and US Chess will give the club API access for this integration, including test access for development. |

---

## 11. Open questions

| # | Question | Who can answer |
|---|---|---|
| Q1 | Which tools hold club data today (spreadsheets, Google Forms, payment apps, email lists)? Can we get the column layouts, without real data, to plan the import? | Board |
| Q2 | Which membership types and prices exist today? Are terms calendar-year or a rolling 12 months? **Partly answered: rolling 12 months from the start date** (2026-12-18). Are there family memberships? | Board, Treasurer |
| Q3 | Is the club a 501(c)(3)? **Answered: yes.** This determines whether donations are tax-deductible and the wording of acknowledgments. | Treasurer |
| Q4 | Which payment methods does the club accept today? Is there an existing merchant account or processor preference? **Partly answered: the club sells through Square today; TCC-OS will use Stripe, and the club stops using Square in R1 (decided 2026-12-17).** Does CaissaChess take entry fees today, and through which processor? | Treasurer, TDs |
| Q5 | Which pairing software do the TDs use? **Answered: CaissaChess.** Does the club also run FIDE-rated events? **Answered: the FIDE TD for a FIDE-rated event submits its rating report through their own process, not through CaissaChess or TCC-OS** (2026-12-17). | TDs |
| Q6 | Which courses, camps, and school programs run today, and roughly how many juniors take part? Any school partnerships? | Board, coaches |
| Q7 | Which adults need background checks or SafeSport training? Who performs the checks, and how often must they be renewed? **Partly answered: everyone with a TD, coach, or volunteer profile needs a passed background check before the role becomes active** (decided 2026-12-23; `FR-VOL-06`). **The process: CalVECHS background checks with fingerprints taken by Certifix Live Scan, and California's mandated-reporter training; paid staff are employees in the club's ADP account** (decided 2026-12-23; `FR-VOL-07`, `FR-VOL-08`). Still open: whether the club is enrolled in CalVECHS (DOJ requires entities that already run checks under Penal Code § 11105.3 to enroll by January 1, 2027), who pays for Live Scan, how often training is renewed, and whether volunteers under 18 are included. | Board |
| Q8 | Which waivers and policies are in use (liability, code of conduct, photo consent)? Who approves their text? **Answered: the club has none today. TCC-OS needs them (TCC-226), and the repository owner approves the text** (2026-12-18). | Board |
| Q9 | Does the club have a website today, and should TCC-OS replace it? **Answered: www.temeculachess.com, to be replaced by TCC-OS in R1** (moved from R4 on 2026-12-17). See Q20. | Board |
| Q10 | Does the club use Google Workspace (for example, through Google for Nonprofits)? An existing newsletter tool? | Board |
| Q11 | What is the hosting budget? Is the club eligible for Google for Nonprofits or any Google Cloud credits? | Treasurer |
| Q12 | Expected scale: number of members, households, events per week, and administrators. Is assumption A1 right? | Board |
| Q13 | Do any families need the app in Spanish or another language? **Answered: no; English only for now** (2026-12-18). | Board |
| Q14 | How long should records of former members, minors, and finances be kept? | Board, Treasurer |
| Q15 | Who approves requirements and sets priorities (the product owner)? | Board |
| Q16 | Which open-source license should this repository use? **Answered: MIT.** | Maintainer |
| Q17 | Which accounting software does the Treasurer use? | Treasurer |
| Q18 | Is there a permitted way to look up US Chess ratings and membership status? **Answered: US Chess has an API for its TD interface.** See Q22. | TDs |
| Q19 | Should this repository move to a GitHub organization owned by the club, in line with `NFR-OPS-09`? | Maintainer, Board |
| Q20 | Where is www.temeculachess.com hosted, and who controls the domain and its DNS? Which pages, articles, and photos should move to the new site? **Partly answered: move whatever can be moved; volunteers supply the rest, so they edit site pages from R1** (2026-12-18). Still open: hosting, domain, and DNS control. | Board |
| Q21 | CaissaChess API: what can it do, how does the club get credentials and test access, and which steps (registration, check-in) stay in CaissaChess? **Partly answered:** the API is documented in the [integration notes](integrations/caissachess.md). The club has an account token (it has more scopes than TCC-OS needs; create a `read` and `write` token before deployment). Still open: whether CaissaChess can provide a test account, and whether the TDs agree to the proposed split of responsibilities. | TDs |
| Q22 | US Chess API: where is the documentation, how does an affiliate or TD get an API key, what are the terms of use, and is there a test environment? Which operations does it support (TD certification lookup, rating report submission, rated results, membership sales, TLA submission)? Player ratings and membership expiry already come from CaissaChess. | TDs |
| Q23 | What do "tournament postings" include: public announcements on the club site, US Chess TLAs, round-by-round pairings and standings, final results, or all of these? **Answered: as much detail as possible; players want it** (2026-12-18; `FR-TRN-08`). | TDs |
| Q24 | How are courses structured and priced today: weekly sessions over a term, drop-ins, camps? Per-course or per-session prices, sibling discounts? What is the refund policy, and who checks students in? | Coaches, Board |
| Q25 | What does "messaging" need to cover: email only, or also SMS and in-app messages? Should members be able to reply to staff? **Answered: email and opt-in SMS, through a provider such as SendGrid (ADR TCC-016). In-app messages are too complex for now** (2026-12-18). Still open: replies to staff. | Board |
| Q26 | Would the TDs run tournaments from a TD console in TCC-OS instead of CaissaChess's own screens? What must it cover before they'd switch? Should CaissaChess record actions under each TD's personal token, or only under the club's account token, with TCC-OS's audit log naming the TD? | TDs |
| Q27 | Payments: which processor, and must stored cards and monthly charges be in R1? **Answered: Stripe, and saved cards with monthly charges are in R1** (decided 2026-12-17; `FR-PAY-09`, see Q4). | Board, Treasurer |
| Q28 | The current site sells physical goods (sets, books) and fundraiser items (Krispy Kreme). The club stops using Square in R1: should TCC-OS sell these, or does the club stop selling them online? **Answered: the club will sell a very limited range of merch** (2026-12-18). Proposed: a Stripe payment link for each item until TCC-OS has a shop (`FR-PAY-10`). | Board |
| Q29 | Does the club run school programs, or field teams in leagues or scholastic team events? Other clubs' sites treat both as core features. **Partly answered: no school club programs; they are a distant ambition** (2026-12-18). Still open: league or scholastic teams. | Board, coaches |
| Q30 | Kibitz: is file exchange (`FR-GAM-03`, `FR-GAM-04`) enough, or should Kibitz run on a server for members (`FR-GAM-05`)? See the [integration notes](integrations/kibitz.md). | Kibitz maintainer, Board |
| Q31 | Does the club have a verified Google Business Profile? Who manages it, and what is its review link? **Answered: the profile is verified, and the repository owner manages it** (2026-12-23). The review link goes on the site when it is built (TCC-227). | Board |
| Q32 | ADP: which product does the club use? Which TDs, coaches, and volunteers are paid employees, and who administers the account? **Partly answered: the club uses RUN Powered by ADP, so employee status is entered by hand** (decided 2026-12-23; `FR-VOL-08`). Still open: which staff are paid employees, and who administers the account. | Board, Treasurer |

---

## 12. Glossary

| Term | Meaning |
|---|---|
| ADR | Architecture Decision Record: a short document recording a technical decision, its context, and its consequences. |
| Bye | A round in which a player doesn't play, either requested in advance or because of an odd number of players. |
| CaissaChess | The tournament software the club's TDs use for registration, pairings, check-in, and rating exports. It has a REST API. |
| Club night | The club's regular evening of casual or rated play. |
| Course | A class or series of lessons with scheduled sessions, a coach, and a fee. |
| FIDE | The International Chess Federation, which issues international ratings and titles. |
| Google Business Profile | The club's listing on Google Search and Maps, where people leave reviews. |
| Guardian | A parent or legal guardian who manages a minor's records and gives consent for them. |
| Household | A group of people, usually a family, who share contacts and billing. |
| Kibitz | A free, open-source chess coach and game database maintained by one of the club's organizers. See the [integration notes](integrations/kibitz.md). |
| Ladder | A ranked list of players in which a player moves up by beating someone above them in a challenge game. |
| MVP | Minimum viable product: the smallest release that delivers real value. Here, R1. |
| Pairing software | Software TDs use to pair rounds and produce rating reports (for example, CaissaChess, SwissSys, WinTD). |
| PGN | Portable Game Notation: the standard text format for chess games, with tags such as Event, Date, White, Black, and Result. |
| PII | Personally identifiable information. |
| Posting | A published tournament announcement, or the pairings, standings, and results posted for a tournament. |
| RPO / RTO | Recovery point objective (how much data could be lost) and recovery time objective (how long until service is restored). |
| SafeSport | Abuse-prevention training and policies. US Chess has a SafeSport policy for adults who work with minors. |
| Scholastic | Youth chess, usually for K–12 students. |
| Section | A division of a tournament, for example by rating range or grade. |
| Simul | A simultaneous exhibition: one strong player plays many opponents at once. |
| Staff | Anyone with a staff role (volunteer, coach, TD, content editor, Treasurer, board member, administrator). |
| Swiss system | The most common tournament format: players aren't eliminated, and each round pairs players with similar scores. |
| TD | Tournament Director: a certified official who runs a tournament and submits it for rating. |
| Testimonial | A quote from a member or family that the club publishes on its site with the author's permission. |
| Time control | How much time each player has, for example G/45;d5 (45 minutes each, with a 5-second delay per move). |
| TLA | Tournament Life Announcement: a listing of an upcoming rated tournament published by US Chess. |
| US Chess | The US Chess Federation, the national governing body, which issues memberships and ratings. |

---

## 13. Document history

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-16 | First draft for review. |
| 0.2 | 2026-12-16 | Q16 answered: the repository uses the MIT license. |
| 0.3 | 2026-12-16 | Club input: CaissaChess and US Chess integrations (new §5.15), content and public website replacing www.temeculachess.com (new §5.14), tournaments and courses rewritten, member messaging, staff admin area. Releases reordered: tournaments (R2), courses (R3), communications and website (R4), then donations, volunteers, and operations (R5). New open questions Q20–Q25. |
| 0.4 | 2026-12-16 | CaissaChess API reviewed ([integration notes](integrations/caissachess.md)): `FR-INT-02`, `FR-INT-03`, and `FR-INT-07` updated to match it; new `FR-INT-08` (club member list sync) and `NFR-PRV-09` (third parties named in the privacy policy). Q21 partly answered. |
| 0.5 | 2026-12-16 | Verified with the club's CaissaChess token: its player lookup returns ratings and US Chess membership expiry, so `FR-INT-02` relies on CaissaChess and R2 no longer depends on US Chess API access. Q21 and Q22 updated. |
| 0.6 | 2026-12-16 | Future TD console added as potential, unscheduled requirements (`FR-TRN-11` to `FR-TRN-14`, `FR-INT-09`), with open question Q26. |
| 0.7 | 2026-12-17 | Review of the current site, a benchmark of other clubs' sites, and the 2026-12-16 planning call. New: first-visit path (`FR-MEM-16`), linked chess identities (`FR-MEM-15`), scholarship application (`FR-MEM-17`), audience tags and guardian check-in (`FR-EVT-11`, `FR-EVT-12`), private lessons (`FR-EDU-10`), sponsor a student (`FR-DON-07`), marketing numbers (`FR-FIN-08`), public policies and concern form (`FR-CMS-10`), FIDE reports (`FR-INT-10`, Won't: the FIDE TD submits them), documented API (`NFR-OPS-11`), and games, ratings, and Kibitz (new §5.16, release R2b). After review: the public site, the cutover from Square (`FR-CMS-07`), and course registration and fees move into R1, with the event registration and clearance tracking they depend on; R4 becomes Communications and content. Stripe chosen, with saved cards and monthly charges in R1 (`FR-PAY-09` now Should); until R2 and R5, tournament entries are paid event sign-ups and donations use a Stripe payment link. Q3, Q5, Q9, and Q27 answered; new Q27–Q30. `FR-EDU-10` is Could while unscheduled. |
| 0.8 | 2026-12-18 | Answers to Q2, Q8, Q13, Q20, Q23, Q25, Q28, and Q29. Memberships run 12 months from their start (`FR-MEM-03`). Waivers and policies are written for TCC-OS. English only for now. Volunteers edit site pages from R1. Tournament postings carry full detail (`FR-TRN-08`). Messaging is email and opt-in SMS (`FR-COM-05` now Should); in-app messages (`FR-COM-07`) and partner schools (`FR-EDU-06`) become Future. New `FR-PAY-10` (a shop for club merch, Could); until then, Stripe payment links. |
| 0.9 | 2026-12-21 | Answers from the workflows review: a first visit is free, with no account and no booking, to open play or a first lesson (`FR-MEM-16`); guardian check-in is enough, with no sign-out at pick-up (`FR-EVT-12`). |
| 0.10 | 2026-12-23 | Community feedback: asking for Google reviews (`FR-CMS-11`, R1), feedback surveys (`FR-COM-08`), testimonials on the club's site (`FR-CMS-12`), and the club's Google rating on the site (`FR-CMS-13`, Could). Everyone is asked for a review the same way, with no rewards, as Google's policies require. New Q31 (the club's Google Business Profile). |
| 0.11 | 2026-12-23 | Basic articles move into R1 (decided 2026-12-23): writing and publishing with categories and images, the articles pages, and pinning an announcement to the home page (`FR-CMS-01`). Starting categories: Announcements, Results and event reports, Why chess, and Club news. Scheduling ahead and members-only articles stay in R4; new `FR-CMS-14` emails an article to members (R4). The consent check covers photos in articles (`FR-CMS-03`); until it is built, the editor confirms consent for people shown. |
| 0.12 | 2026-12-23 | Background checks: every TD, coach, and volunteer needs a passed background check, and their role stays pending until one is recorded (`FR-VOL-06`, R1). `FR-VOL-02` lists mandated-reporter training among clearances, following California's AB 506. Q7 partly answered; Q31 answered (the club's Google Business Profile is verified). |
| 0.13 | 2026-12-23 | Staff governance (decided 2026-12-23): an onboarding checklist for every TD, coach, and volunteer, with a yearly CalVECHS waiver, Certifix Live Scan fingerprints, the DOJ CalVECHS result, and mandated-reporter training (`FR-VOL-07`); paid staff are employees in the club's ADP account, the system of record for pay (`FR-VOL-08`). Roles stay pending until the checklist is complete (`FR-VOL-06`). New integrations rows; Q7 updated; new Q32 (ADP). |
| 0.14 | 2026-12-23 | ADP product (decided 2026-12-23): the club uses RUN Powered by ADP. ADP API Central is not offered for RUN, so employee status stays a manual entry (`FR-VOL-08`). Current systems and integrations rows updated; Q32 partly answered. |
