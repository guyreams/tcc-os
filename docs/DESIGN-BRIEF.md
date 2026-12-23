# TCC-OS: functionality brief for design mockups

As of 2026-12-23. Related: [Requirements](REQUIREMENTS.md) · [Backlog](BACKLOG.md) · [Workflows](WORKFLOWS.md)

## Overview

TCC-OS is one web app with three parts: the club's public website, a signed-in area for members and families, and an admin area for club staff. It replaces www.temeculachess.com, which today is a Square Online store with an embedded Google Calendar and Google Forms. It also replaces the spreadsheets staff use to track members. The Temecula Chess Club is a volunteer-run 501(c)(3) non-profit.

There is no native mobile app. It is a single responsive web app, and it must work well on phones because volunteers check people in on a phone or tablet at the door.

| Part | Who uses it | What it's for |
| --- | --- | --- |
| Public site | Anyone, signed out | Learn about the club, see the schedule and tournaments, join, sign up for classes and events, donate |
| Member area | Members and parents, signed in | Profile and household, membership and renewal, registrations, payments and receipts |
| Admin area | Club staff, each seeing only what their role allows | People, memberships, schedule, check-in, classes, tournaments, payments, website content, reports |

Start with the first release (R1). The [Priorities](#priorities) section shows when each feature ships. The full detail is in the [requirements](https://github.com/guyreams/tcc-os/blob/main/docs/REQUIREMENTS.md) and [backlog](https://github.com/guyreams/tcc-os/blob/main/docs/BACKLOG.md) on GitHub. Codes such as FR-MEM-04 in this brief refer to requirements there.

## Who uses it

One person can hold several roles: a parent can also be a volunteer and a board member. Roles add up. The navigation should grow with a person's roles rather than switch between separate apps. "Staff" means any role from Volunteer down, and each staff member sees only the admin screens their roles allow.

| Role | Who they are | What they do in TCC-OS |
| --- | --- | --- |
| Public visitor | Anyone, not signed in | Read the site, view the schedule and tournaments, come for a free first visit, join, sign up for classes and events, donate |
| Member | Adult member | Manage their profile, renew, register for things, view their own history and receipts |
| Guardian | Parent or legal guardian of a junior | Everything a member does, for the whole household; consent on a child's behalf |
| Junior | Member under 18 | Usually no login: a guardian manages them. Under-13s never have a login; 13–17 may get a limited one later |
| Volunteer | Helps run club activities | Check people in at the door, see rosters for their events, sign up for shifts (later) |
| Coach | Teaches classes | See class rosters, check students in, message class families, record progress |
| Tournament Director (TD) | Certified official who runs tournaments | Set up tournaments, manage entries, post pairings and results |
| Content editor | Maintains the website | Edit site pages, write articles, upload photos |
| Treasurer | Club finance officer | Payments, refunds, reconciliation, donor thank-you letters, financial reports |
| Board member | Elected director or officer | Dashboards and reports, club documents |
| Administrator | Technical or operations lead | Settings, roles, audit log |

The heaviest users are guardians signing up their children, and volunteers checking people in on a phone at club night. Design for them first.

## Public site

The public site launches in R1 with the home, schedule, classes, join, policies, about, articles, and merch pages, and replaces the Square store at that point. Content is moved from the current site where possible. From R1, volunteers create and edit page text and images themselves, so they can supply the rest. Other pages arrive with their releases.

| Page | What it shows and does | Release |
| --- | --- | --- |
| Home | Upcoming events, a pinned announcement, latest articles, featured photos, testimonials from members and families, a "Review us on Google" link, and clear routes to a free first visit, joining, and class sign-up | R1 (photos and testimonials fill in from R4) |
| Schedule | Club calendar as a month view and a list. Event types include club night, casual play, class session, camp, tournament, lecture, simul, social, meeting, and outreach. Filters by audience (kids, adults, beginners, women and girls, all). Calendar subscribe link (iCal) | R1 |
| Event page | Date, time, place, description, capacity, member and non-member price, register button, and a waitlist when full | R1 |
| Classes | List of classes with level, coach, age or grade range, location, sessions, and price (whole course or drop-in, member and non-member) | R1 |
| Class page | Details, session dates, spots left, register and pay, or join the waitlist | R1 |
| Free trial and guest visit | A first visit is free, with no account and no booking: anyone can come to open play or a first lesson. An optional short form lets a visitor say they're coming. Replaces today's Google Form | R1 |
| Join | Choose a membership type (such as adult, junior, senior, family), add household members, accept waivers, pay once or monthly. A membership runs 12 months from the day it starts | R1 |
| Policies | Code of conduct, safe play and youth-protection policy, privacy policy, and a private form to raise a concern with designated board members | R1 |
| About and other pages | Pages volunteers create and edit: about the club, and content moved from the current site | R1 |
| Merch | A small range of club merchandise, each item bought through a Stripe payment link | R1 |
| Donate | In R1, a link to a Stripe payment page. From R5, a full donation form: one-time or monthly, optionally for a fund or campaign | R1 link, R5 form |
| Tournaments | List of upcoming and past tournaments | R2 |
| Tournament page | The full announcement, as detailed as possible, because players read every line: dates, venue and parking, sections, time control, rounds and round times, bye policy, entry fees by date and membership, prizes, rating system, required memberships, registration deadline, TD, and contact. Advance entry list. Live pairings and standings each round, readable on a phone. Final results | R2 |
| Leaderboard | Club ratings and rating gains, most active players, honor roll of club champions, challenge ladder | R2b |
| Game database | Club games by player, event, and opening, with head-to-head records; a viewer for a single game | R2b |
| Articles | Article list by category (Announcements, Results and event reports, Why chess, Club news), and the article page. A results or event report links to its event or tournament and its photos | R1 (scheduled and members-only articles in R4) |
| Photos | Albums, each linked to an event, tournament, or class | R4 |
| Contact | Contact form with spam protection | R4 |
| Coach directory | Coaches who opt in, with a way to request a private lesson | Later (Could) |

Until R2, tournament entries are sold as paid event sign-ups on an event page, not through a tournament page. The design should let a tournament later become its own richer page without changing where it sits on the schedule.

The site keeps the domain www.temeculachess.com. Old URLs redirect to their new pages at cutover.

## Member area

The member area is built around the household, because a parent usually acts for one or more children. Every screen that registers, pays, or consents needs a clear "for whom" choice across the household.

| Screen | What it shows and does | Release |
| --- | --- | --- |
| Sign in | Sign in with Google, or with a one-time link or code sent by email. No passwords to design. Staff with access to personal or financial data also get a second-factor step | R0 |
| My account home | Membership status and renewal date, upcoming registrations for everyone in the household, and prompts that need action (renew, accept an updated waiver, missing info) | R1 |
| Profile | Name, preferred name, contact details, address, date of birth, emergency contact. Linked chess identities: US Chess ID, FIDE ID, Chess.com, Lichess, Kibitz, other sites. US Chess ratings and membership expiry fill in automatically from R2. A profile photo and settings for what other members can see are also planned, at low priority | R1 |
| Household | Adults and children, primary and billing contacts. Add a child, edit their details, and choose what is shown publicly for them (name, photos, games) | R1 |
| Membership | Current status (pending, active, grace period, expired, cancelled), dates and history. A membership runs 12 months from its start date. Renew, or switch to monthly payment with a card saved at Stripe | R1 |
| Registrations | Classes and events for each household member, waitlist position, withdraw. Tournaments join this list in R2 | R1 |
| Payments and receipts | Payment history with a receipt for each, and the saved card for monthly payments (managed on Stripe's page) | R1 |
| Attendance | Which club nights, events, and class sessions each person attended | R1 |
| Waivers and consents | Liability waiver, code of conduct, photo and media consent, privacy policy: what was accepted, by whom, for whom, and when. New versions ask for acceptance at next sign-in | R1 |
| Email and text preferences | Which optional emails and text messages to receive, with unsubscribe. Text messages start in R4 | R1 |
| Guardian check-in | A parent scans a QR code at the door (or uses a wall tablet) to check a child in at drop-off. There's no sign-out at pick-up | R1 |
| My games | Submit a game (upload or paste PGN), link it to a club event, round, and opponent. List of my games, export to PGN. A guardian submits for a child | R2b |
| Game analysis | A link to a Kibitz-annotated game, player profile, or prep sheet | Later (Could) |
| Scholarship request | A private form for a family to ask for a reduced or free membership or class | Later (Could) |
| Junior login | A limited view for ages 13–17, with guardian consent, such as their own schedule | Later (Could) |

Scholarship status is private: it is never shown publicly or to other members.

## Admin area

The admin area is one place where staff run every part of the club, with menus built from each person's roles and a search across people and events. A volunteer who only does check-in should see a very short menu, while an administrator sees all of it.

| Area | Main users | What it covers | Release |
| --- | --- | --- | --- |
| Dashboard | Board, administrators | Active members by type, new, renewed, and lapsed members for a period, upcoming events, revenue for a period | R1 |
| People | Administrators, staff | Search and filter people, open a person's record (membership, payments, attendance, consents, trial and guest visits, clearances), edit. Fields shown depend on role. CSV import of existing members with a preview and duplicate review; merge duplicates | R1 |
| Memberships | Administrators | Membership types with price and age rules; every membership runs 12 months from its start. Grant a scholarship or fee waiver with a reason | R1 |
| Schedule | Staff | Create events and weekly series, cancel or move one date, set type, capacity, visibility (public, members only, internal), audience tags, and member and non-member prices | R1 |
| Check-in | Volunteers, coaches | Phone-first. Find a person in a few keystrokes, see status and flags (waiver missing, membership expired), check in with one tap, add a walk-in, take a drop-in fee in cash or by card | R1 |
| Registrations | Staff | Who signed up for each event or class, the waitlist, and who gets the next spot. Discount codes and change notices come in R2 | R1 |
| Classes | Staff, coaches | Create a class with its sessions, coach, level, ages, capacity, and prices. In R3, coaches check students in from a roster, see restricted medical and allergy notes for their own students, and apply sibling discounts and the refund policy | R1, R3 |
| Payments | Treasurer | Record cash and check payments, issue refunds, see every payment and its line items. Payout reconciliation in R5 | R1 |
| Volunteers | Administrators | Volunteer profiles and youth-protection clearances (background check, mandated-reporter training, SafeSport) with expiry dates. Each new TD, coach, or volunteer has an onboarding checklist: a yearly CalVECHS waiver, fingerprints at Certifix Live Scan, the DOJ result, mandated-reporter training, and, for paid staff, their ADP employee ID. They stay pending, with no access to rosters or minors' information, until it is complete; only designated board members see background check results. A lapsed clearance warns or blocks assignment to youth activities. Certifications in R3, shifts and hours in R5 | R1 |
| Site pages | Content editors, volunteers | Create and edit page text and images, including the about page, content moved from the current site, and the merch page with its Stripe links | R1 |
| Tournaments | TDs | Set up a tournament and its sections (created or linked in CaissaChess) with every detail of the posting, review entries and eligibility flags, see sync status and errors with CaissaChess and retry, publish the posting, pairings, and results | R2 |
| Games and ratings | Staff | Manage the club game database, leaderboard, and ladder; export games and identities for Kibitz | R2b |
| Messaging | Staff | Announcements by email or text message to groups (all members, guardians of juniors, volunteers, an event's registrants, lapsed members). Message one person, a household, a class's families, or a tournament's players. Editable templates. Texts go only to people who opted in | R4 |
| Articles and photos | Content editors | Articles from draft to published, with a category, and pinning an announcement to the home page; scheduling ahead comes later. Photo albums with bulk upload from a phone, and a consent check that tags who is shown and keeps out anyone without media consent. Member photo submissions to approve | R1 (articles), R4 (scheduling, albums, consent check) |
| Donations | Treasurer | Donations, IRS-compliant thank-you letters, annual giving statements, in-kind gifts, campaigns, sponsors, grants | R5 |
| Reports | Treasurer, board | CSV exports (each one logged), income by category, accounting export, program and impact reports, year-end pack | R1 (exports), R5 |
| Settings | Administrators | Club name, address, EIN, logo, email sender, fees, waiver and policy text with versions; assign roles; audit log viewer; full data export; delete or anonymize a person | R1 |
| Equipment and documents | Administrators, board | Equipment catalog and check-out; bylaws, policies, and minutes; board roster | R5 (Could) |

Check-in is the screen most worth getting right: a volunteer at the door, on a phone, with a queue of families, and no training (requirement NFR-UX-03).

## Key flows to mock up

These seven flows carry most of the club's traffic. The first six ship in R1. Mock each one end to end on a phone, including the waiting and error states.

### Join the club (R1)

1. A visitor chooses Join and picks a membership type, such as adult, junior, senior, or family, seeing the price. A membership runs 12 months from the day it starts.
2. They sign in with Google or an email link, which creates their account.
3. They enter their household: adults and children, with a date of birth for each child.
4. They accept the waiver, code of conduct, and privacy policy, and choose photo and media consent, for themselves and each child.
5. They choose to pay once or monthly, and pay on Stripe's hosted page.
6. They return to a confirmation screen, and a receipt is emailed. The membership turns active only once Stripe confirms the payment, so design a short "confirming your payment" state.

### Sign a child up for a class (R1)

1. A parent finds a class from the classes page or the schedule, and sees the age range, sessions, spots left, and price.
2. They sign in and pick which household member is attending.
3. They see the right price: member or non-member, whole course or a single session.
4. They pay on Stripe's page and get a confirmation and receipt.
5. If the class is full, they join the waitlist instead. When a spot opens, they're emailed and asked to pay.

### First visit (R1)

1. A visitor comes to open play or a first lesson for free, with no account and no booking. They can fill in a short form to say they're coming, or just turn up.
2. At the door, the volunteer finds them or adds them as a guest, and the visit goes on their record.
3. Afterwards, the visitor is invited to join, and to review the club on Google.

### Club night check-in (R1)

1. A volunteer opens tonight's event on their phone.
2. They type a few letters of a name. Each result shows membership status and any flags, such as a missing waiver or an expired membership.
3. One tap checks the person in.
4. For a walk-in, they add the person in a few fields and take the drop-in fee in cash or by card.

### Parent drop-off (R1)

1. A parent scans the QR code at the door, or uses a wall tablet.
2. They pick their child and check them in. The record shows who dropped the child off and when. There's no sign-out at pick-up.

### Renew (R1)

1. A member gets a reminder email a set number of days before their membership expires.
2. They sign in and renew in one step, or switch to monthly payment with a saved card.
3. If a waiver or policy has changed, they accept the new version first.

### Enter a tournament (R2)

1. A player or parent opens the tournament page, picks a section, and can request byes for some rounds.
2. The system checks rating limits, age or grade, and current US Chess membership, and flags any problem for the TD.
3. They pay the right rate: early or late, member or non-member.
4. They appear on the advance entry list, where a parent chooses how a child's name is shown. During the event they follow pairings and standings on a phone.

## Priorities

Design R1 in full first. It is the first release people will use, and it replaces the Square store. Later releases add screens to the same three areas, so leave room for them in the navigation without designing them in detail yet.

**R1 screen map: 34 screens in three areas.** The two screens in bold are used on a phone at the door.

| Public site | Member area | Admin area |
| --- | --- | --- |
| Home | Sign in | Dashboard |
| Schedule | Account home | People and import |
| Event page | Profile and chess IDs | Membership types |
| Classes | Household | Schedule |
| Class page | Membership | **Check-in** |
| Trial or guest visit | Registrations | Registrations |
| Join | Payments and receipts | Classes |
| Policies, concern form | Attendance | Payments |
| About and other pages | Waivers and consents | Volunteers, clearances |
| Merch (Stripe links) | Message preferences | Site pages |
| Donate (Stripe link) | **Parent QR check-in** | Reports and exports |
| | | Settings, roles, audit |

Every card payment, from any area, goes to Stripe's hosted page and returns to TCC-OS. That covers joining, classes, events, merch, and donations from the public site; renewals and the saved card for monthly payments from the member area; and refunds and card drop-in fees from the admin area.

The backlog's design task (TCC-215) asks for four home page directions. A pre-vote narrows them, then the club votes. The same task asks for diagrams of the key flows that work whatever look is chosen.

| Release | What it adds for users | Suggested design depth now |
| --- | --- | --- |
| R0: Foundations | Sign-in, roles, and the audit log; nothing public yet | Sign-in screen |
| R1: Membership MVP | Public site; join and renew, with monthly payment; class and event sign-up and payment, with tournament entries sold as paid events; schedule; volunteer and parent check-in; site pages volunteers edit; articles; a link to review the club on Google; merch through Stripe links; admin basics; volunteer clearances | Full mockups |
| R2: Tournaments | Tournament pages, online entry with eligibility checks, live pairings and results, US Chess ratings on profiles | Tournament page and entry flow |
| R2b: Games, ratings, and Kibitz | Game submission, club game database, leaderboard, challenge ladder, exports for Kibitz | Sketches of the leaderboard and a game page |
| R3: Courses | Coach check-in from rosters, restricted medical notes, sibling discounts, refund policy, certifications | Coach roster on a phone |
| R4: Communications and content | Email and text messages to members and groups, feedback surveys, scheduled, members-only, and emailed articles, photo albums with consent checks, testimonials, a home page that features them | Album pages and a testimonials block |
| R5: Donations, volunteers, and operations | Donation form, donor thank-you letters, finance reports, volunteer shifts, equipment, documents | Not yet |
| Future | A TD console for running tournaments inside TCC-OS | Not yet |

The last column is a suggestion for the designer's time, not a club decision.

## Design requirements

These rules apply to every screen. Most come from the club's duty to protect children's data, and from the fact that the people at the door are unpaid volunteers.

| Topic | Requirement | What it means for the design |
| --- | --- | --- |
| Phones first | Every screen works on phones and tablets; check-in and attendance are designed for them first. Public pages load fast on mobile | Start each layout at phone width. Large tap targets at the door. Keep images on public pages light |
| Accessibility | WCAG 2.2 Level AA, checked automatically in the build | Colour contrast, visible focus, tap targets of at least 24 by 24 pixels, labels on every field, and never colour alone to show status (for example, expired versus active) |
| No training needed | A volunteer can check someone in, look someone up, or record a cash payment without training | Obvious primary actions, plain words, few steps |
| Children's privacy | A child's full name and photo are never public without a parent's consent. Parents choose how a child's name appears on entry lists, leaderboards, and games | Show the consent choice where it applies. Design the public view of a child with and without consent |
| Sensitive fields | Date of birth, medical and allergy notes, emergency contacts, clearance status, and scholarship status are shown only to roles that need them | Design records that hide these fields for most staff. Scholarship status never appears publicly or to other members |
| Photos | Before an album goes public, staff confirm who is shown; anyone without media consent is kept out. Location data is removed from uploads | Album tools need a tag-and-confirm step and a clear "held back" state |
| Payments | Card details are entered only on Stripe's hosted page, never in TCC-OS. A payment counts only when Stripe confirms it | Don't design card forms. Design the hand-off to Stripe, the return, a brief "confirming payment" state, and the receipt |
| Sign-in | Google account, or a one-time link or code by email. Staff with access to personal or financial data use a second factor | No password screens. Design the "check your email" step and the second-factor step |
| Translation | English only for now. Interface text is kept out of the code so the app can be translated later | No language switch. Avoid words baked into images |
| Email and text | Receipts and confirmations are emailed. Reminders and announcements go by email, or by text message to people who opt in. Anything optional has an unsubscribe | Include simple email and text message templates in the design system |
| Sample data | Mockups must use made-up people. No real members, families, or children, by name or photo | Use invented names and stock or illustrated photos throughout |

The repo has no brand guide. The club's logo is a setting in the admin area, so ask the board for logo files and any colours they want kept.

## Out of scope

TCC-OS will not include these, so they need no screens:

- Playing chess online. Members use existing sites, which they can link on their profile.
- Pairing tournament rounds. TDs pair in CaissaChess. A TD console inside TCC-OS is a possible future feature.
- Messaging inside the app. Messages go by email or text message.
- School club programs, which are a distant ambition.
- Full accounting. TCC-OS exports to the Treasurer's accounting software.
- Native iPhone or Android apps. The web app works on phones instead.
- FIDE rating reports. The FIDE TD handles them through their own process.
- Online board elections or member voting.

## Open questions that affect the design

The board and the club's coaches still need to answer these. Where an answer is missing, design for the flexible case.

| # | Question | Why it matters for the design | Who answers |
| --- | --- | --- | --- |
| Q2 | Which membership types and prices exist? Is there a family membership? | The join and renewal screens | Board, Treasurer |
| Q24 | How are classes structured and priced: weekly terms, drop-ins, camps, sibling discounts, refunds? | The class list, class page, and sign-up flow | Coaches, Board |

The waiver, code of conduct, photo consent, and privacy policy are being written for TCC-OS, since the club has none today. Use placeholder text in the mockups.
