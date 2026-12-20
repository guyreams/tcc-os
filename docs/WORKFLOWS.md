# TCC-OS Workflows

A screen-by-screen walkthrough of what people do on the new site. It describes the flow only: what each person sees, what they do, and where that takes them. The look is a separate decision (backlog item TCC-215).

This is a proposal for the team to react to, not a specification. Where the [requirements](REQUIREMENTS.md) were silent, a choice was made so there would be something concrete to agree or disagree with. Those choices are listed under [Open questions](#open-questions).

## How to read this

- **One flow per section.** Each row of a table is one screen: what the person sees, then what they do to reach the next one.
- **Say what is wrong.** Too many steps, the wrong order, or something missing: change the table in a pull request, or raise it with the team.
- **Requirements** lists the requirement IDs each flow draws on, so a change here can be checked against them.

## The flows

| Flow | Who | What it covers |
|---|---|---|
| First visit | Families | Find the schedule and book a free trial class without an account. |
| Join | Families | Pick a membership, add the household, sign the consents, pay. |
| Class sign-up | Families | Choose a child and a class, pay once, see it under My account. |
| My account | Families | One place for memberships, classes, payments, and chess IDs. |
| Tournament entry and tournament day | Players | Pick an event, pass the US Chess ID check, pay; then check in and follow pairings by phone. |
| Check-in | Everyone | A parent scans a code at the door. Staff see who is in the room. |
| Run the club | Staff | Add events to the schedule, see who signed up, message a class. |

## 1. First visit: home page to a booked free trial

**Who:** A family that has never been to the club.

**Requirements:** `FR-CMS-04`, `FR-EVT-11`, `FR-MEM-16`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Home | This week’s schedule, a “First time here?” strip, and three ways in: learn, play, compete. | Taps “Try a class free”. |
| 2 | Classes | Each class with its level, days, times and price. The free trial is marked on each. | Picks a class and a date. |
| 3 | Trial booking | A short form: parent’s name and email, child’s name. No account and no payment. | Submits the form. |
| 4 | Confirmation | Date, time, address and what to bring. The same details arrive by email. | Adds it to their calendar. |
| 5 | After the visit | An email the next day with a link to join and sign up for the class. | Taps “Join the club”. |

## 2. Join: pick a membership, add the family, pay

**Who:** A parent or an adult player joining for the first time.

**Requirements:** `FR-MEM-03`, `FR-IAM-01`, `FR-MEM-02`, `FR-MEM-07`, `FR-PAY-01`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Membership | Junior, Regular and Senior, each with its price and what it includes. | Picks one. |
| 2 | Account | Sign in, or create an account with a name and email. | Continues. |
| 3 | Household | Each family member on the account. A parent adds children; children have no login. | Picks who the membership is for. |
| 4 | Consents | The waiver, code of conduct and photo consent, signed once per person. | Agrees and continues. |
| 5 | Payment | Stripe checkout with the total. A receipt arrives by email. | Pays, then lands on My account. |

## 3. Class sign-up: pick a child, pick a class, pay

**Who:** A parent signing a child up for a class.

**Requirements:** `FR-EVT-11`, `FR-EDU-02`, `FR-EDU-07`, `FR-PAY-03`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Classes | The class list, which can be filtered to kids, adults or beginners. | Picks a class. |
| 2 | Who is it for | Family members on the account, with a note if one has no membership yet. | Picks a child, or adds one. |
| 3 | Review | The class, its dates and price, and the family discount if it applies. | Confirms. |
| 4 | Payment | Stripe checkout. A missing membership is added to the same payment. | Pays. |
| 5 | Confirmation | The class now shows under My account with the first session date. | Done. |

## 4. My account: one place for the whole family

**Who:** Anyone with an account. After any payment a family lands here.

**Requirements:** `FR-MEM-08`, `FR-MEM-15`, `FR-EVT-12`

| Panel | What it shows |
|---|---|
| Family | Each person on the account. A parent edits contact details for everyone. |
| Memberships | Who is current, when each expires, and a renew button. |
| Classes and events | What each person is signed up for, with the next date. |
| Payments | Every receipt, and anything still owed. |
| Chess IDs | US Chess, FIDE, Chess.com, Lichess, Kibitz and others, per person. |
| Door code | The family’s code for checking in at the club. |

## 5. Tournament entry: US Chess ID checked before paying

**Who:** A player, or a parent entering a child.

**Requirements:** `FR-TRN-02`, `FR-TRN-03`, `FR-PAY-01`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Tournaments | Upcoming events with date, format, time control, entry fee and who can enter. | Picks an event. |
| 2 | Player | Family members on the account. | Picks who is playing. |
| 3 | Eligibility | US Chess ID and expiry checked automatically. Rating and section shown. | Fixes anything flagged, or continues. |
| 4 | Payment | Stripe checkout for the entry fee. | Pays. |
| 5 | Confirmation | A place on the entry list. The TD’s pairing software receives the entry. | Done until the day. |

## 6. Tournament day: check in, then pairings by phone

**Who:** A player at the event.

**Requirements:** `FR-TRN-09`, `FR-TRN-04`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Arrival | The check-in desk, or the door code on their phone. | Checks in. The TD sees them as present. |
| 2 | Pairings | Each round on the event page once the TD confirms it: board, color and opponent. | Finds their board. |
| 3 | Standings | The table, updated after each round. | Checks between rounds. |
| 4 | Results | Final standings and prizes on the event page. | Shares the link. |

## 7. Check-in: a parent scans, staff see the room

**Who:** A parent at the door, then the staff member or coach inside.

**Requirements:** `FR-EVT-12`, `FR-EVT-03`, `FR-EDU-03`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | At the door | A code on the wall, or a tablet. | The parent scans it with their phone. |
| 2 | Pick who | Family members with something booked today. | Taps each child being dropped off. |
| 3 | Checked in | A confirmation with the class and the room. | Shows it to the coach if asked. |
| 4 | Staff view | Everyone expected today, who has arrived, and who dropped them off. | Checks in walk-ins by name. |
| 5 | Pick-up | The same code. | The parent signs each child out. |

## 8. Staff: add an event once, it shows everywhere

**Who:** A staff member setting the schedule.

**Requirements:** `FR-EVT-01`, `FR-EVT-02`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Schedule | The calendar of classes, club nights, tournaments and other events. | Taps “Add event”. |
| 2 | Event details | Type, title, date and time, room, audience and price, with an option to repeat weekly. | Saves. |
| 3 | Published | The event on the public schedule, the home page and the calendar feed. | Nothing more to do. |
| 4 | Changes | One date or the whole series, open for editing or cancelling. | Saves. People signed up get an email. |

## 9. Staff: see who signed up and message the class

**Who:** A coach or staff member running a class.

**Requirements:** `FR-EDU-03`, `FR-EVT-04`, `FR-COM-03`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Class roster | Each student, their guardian’s contact, paid or not, and membership status. | Opens today’s session. |
| 2 | Attendance | Who checked in today and who didn’t. | Marks a walk-in or fixes a mistake. |
| 3 | Message | A message box addressed to the guardians of this class. | Writes it and sends by email. |
| 4 | History | Each student’s attendance over the term. | Spots who has stopped coming. |

## Open questions

| # | Question | Status |
|---|---|---|
| 1 | Where do tournament entries go between the Square store closing in R1 and tournaments being built in R2? | Answered 2026-12-17: entries are paid event sign-ups in TCC-OS until R2 (TCC-224). |
| 2 | Are saved cards and monthly billing needed on day one? | Answered 2026-12-17: yes, in R1 (`FR-PAY-09`, Q27). |
| 3 | Signing in: an emailed link, a password, or both? | `FR-IAM-01` allows a Google account or an emailed link or code; the exact approach is an ADR. |
| 4 | Pick-up: must parents sign children out, or is check-in enough? `FR-EVT-12` records sign-out but doesn't say whether it is required. | Open |
| 5 | Free trial: bookable with no account, as drawn in flow 1, or account first? `FR-MEM-16` says "without joining" but doesn't mention an account. | Open |
| 6 | Class sign-up adds a missing membership to the same payment (flow 3). Is that right, or should joining come first? | Open |

## What happens next

1. The team marks up the flows.
2. The flows are revised from those notes.
3. The team votes on the home page designs (TCC-215).

## Document history

| Date | Change |
|---|---|
| 2026-12-19 | First version, converted from the workflow walkthrough slides of 2026-12-18. Open questions 1 and 2 updated with the answers recorded in the requirements on 2026-12-17. |
