# TCC-OS Workflows

A screen-by-screen walkthrough of what people do on the new site. It describes the flow only: what each person sees, what they do, and where that takes them. The look is a separate decision (backlog item TCC-215).

This is a proposal for the team to react to, not a specification. It follows the seven key flows in the [design brief](DESIGN-BRIEF.md) and adds the screens around them. Where the brief and the [requirements](REQUIREMENTS.md) were silent, a choice was made so there would be something concrete to agree or disagree with. Those choices are listed under [Open questions](#open-questions).

## How to read this

- **One flow per section.** Each row of a table is one screen: what the person sees, then what they do to reach the next one.
- **Say what is wrong.** Too many steps, the wrong order, or something missing: change the table in a pull request, or raise it with the team.
- **Release** says when the flow ships. **Requirements** lists the requirement IDs it draws on.
- Every card payment goes to Stripe's hosted page and returns to TCC-OS. Sign-in is Google or a one-time link or code by email.

## The flows

| # | Flow | Who | Release |
|---|---|---|---|
| 1 | First visit | Families | R1 |
| 2 | Join | Families, adult players | R1 |
| 3 | Class sign-up | Families, adult players | R1 |
| 4 | Renew | Members | R1 |
| 5 | My account | Members and guardians | R1 |
| 6 | Club night check-in | Volunteers | R1 |
| 7 | Parent drop-off | Guardians | R1 |
| 8 | Staff: set the schedule | Staff | R1 |
| 9 | Staff: registrations, rosters, and messages | Staff, coaches | R1, R3, R4 |
| 10 | Tournament entry | Players, guardians | R2 |
| 11 | Tournament day | Players | R2 |

## 1. First visit: home page to a free first visit

**Who:** A family or player that has never been to the club.

**Release:** R1

**Requirements:** `FR-CMS-04`, `FR-EVT-11`, `FR-MEM-16`, `FR-EVT-03`, `FR-CMS-11`

A first visit is free, with no account and no booking: anyone can come to open play, or to a first lesson of a class (decided 2026-12-21).

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Home | This week’s schedule, a “First time here?” strip, and clear routes to a free first visit, class sign-up, and joining. | Taps “Come for free”. |
| 2 | Schedule | Open play and classes, with level, age range, days and times. A first visit to either is free. | Picks a night or a class. |
| 3 | Let us know (optional) | A short form: parent’s name and email, child’s name. No account and no payment. Visitors can skip it and just come. | Submits the form, or skips it. |
| 4 | Confirmation | Date, time, address and what to bring. The same details arrive by email. | Adds it to their calendar. |
| 5 | At the club | The volunteer at the door finds them, or adds them as a guest in a few fields. The visit goes on their record. | Plays, or joins the lesson. |
| 6 | After the visit | An email the next day inviting them to join and sign up for the class, with a link to review the club on Google. | Taps “Join the club”. |

## 2. Join: pick a membership, add the family, pay

**Who:** A parent or an adult player joining for the first time.

**Release:** R1

**Requirements:** `FR-MEM-03`, `FR-IAM-01`, `FR-MEM-02`, `FR-MEM-07`, `FR-PAY-01`, `FR-PAY-09`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Membership | Each membership type, such as adult, junior, senior or family, with its price. A membership runs 12 months from the day it starts. | Picks one. |
| 2 | Sign in | Sign in with Google, or with a one-time link or code sent by email. This creates the account. There are no passwords. | Signs in. |
| 3 | Household | Adults and children on the account, with a date of birth for each child. Children have no login. | Adds family members and picks who the membership is for. |
| 4 | Consents | The waiver, code of conduct and privacy policy, and a photo and media consent choice, for themselves and each child. | Accepts and chooses. |
| 5 | Payment | A choice to pay once or monthly, then Stripe’s hosted page with the total. | Pays. |
| 6 | Confirmation | A short “confirming your payment” state, then the active membership. A receipt arrives by email. | Lands on My account. |

The membership turns active only once Stripe confirms the payment.

## 3. Class sign-up: find a class, pick who, pay

**Who:** A parent signing a child up, or an adult signing themselves up.

**Release:** R1

**Requirements:** `FR-EVT-11`, `FR-EDU-01`, `FR-EDU-02`, `FR-EDU-07`, `FR-PAY-03`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Classes | The class list from the classes page or the schedule, which can be filtered to kids, adults or beginners. Each class shows age range, sessions, spots left and price. | Picks a class. |
| 2 | Sign in and pick who | Family members on the account. | Signs in and picks who is attending, or adds a child. |
| 3 | Price | The right price for that person: member or non-member, whole course or a single session. | Confirms. |
| 4 | Payment | Stripe’s hosted page. | Pays. |
| 5 | Confirmation | The class under Registrations in My account, with the first session date. A receipt arrives by email. | Done. |

If the class is full, the parent joins the waitlist instead. When a spot opens, they are emailed and asked to pay.

## 4. Renew

**Who:** A member whose membership is about to expire.

**Release:** R1

**Requirements:** `FR-MEM-07`, `FR-PAY-09`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Reminder email | A reminder a set number of days before the membership expires. | Taps the link. |
| 2 | Sign in | Google, or a one-time link or code by email. | Signs in. |
| 3 | Updated consents | Only if a waiver or policy has changed: the new version. | Accepts it. |
| 4 | Renew | The membership, its new end date and price, with the option to switch to monthly payment with a saved card. | Renews in one step. |

## 5. My account: one place for the whole household

**Who:** Members and guardians. After any payment a family lands here.

**Release:** R1

**Requirements:** `FR-MEM-08`, `FR-MEM-15`, `FR-MEM-07`, `FR-EVT-04`, `FR-EVT-12`, `FR-COM-02`

| Screen | What it shows and does |
|---|---|
| Account home | Membership status and renewal date, upcoming registrations for everyone in the household, and prompts that need action. |
| Profile | Contact details and linked chess identities: US Chess, FIDE, Chess.com, Lichess, Kibitz and others. |
| Household | Adults and children. A parent edits details for each child and chooses what is shown publicly for them. |
| Membership | Status, dates and history. Renew, or switch to monthly payment. |
| Registrations | Classes and events for each person, waitlist position, withdraw. |
| Payments and receipts | Every payment with its receipt, and the saved card for monthly payments. |
| Attendance | Which club nights, events and class sessions each person attended. |
| Waivers and consents | What was accepted, by whom, for whom, and when. |
| Email and text preferences | Which optional messages to receive. |
| Guardian check-in | The household's code for checking children in at the door. |

## 6. Club night check-in

**Who:** A volunteer at the door, on a phone, with no training.

**Release:** R1

**Requirements:** `FR-EVT-03`, `FR-EVT-04`, `NFR-UX-03`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Tonight’s event | The event open on the volunteer’s phone. | Types a few letters of a name. |
| 2 | Search results | Each person with their membership status and any flags, such as a missing waiver or an expired membership. | Taps once to check the person in. |
| 3 | Walk-in | A few fields to add someone who is not in the system. | Adds them and takes the drop-in fee in cash or by card. |
| 4 | Room view | Everyone expected, who has arrived, and who dropped each child off. | Keeps the queue moving. |

## 7. Parent drop-off

**Who:** A parent or guardian at the door.

**Release:** R1

**Requirements:** `FR-EVT-12`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | At the door | A QR code on the wall, or a wall tablet. | Scans the code with their phone. |
| 2 | Pick who | Family members with something booked today. | Taps each child being dropped off. |
| 3 | Checked in | A confirmation with the class and the room. The record shows who dropped the child off and when. | Shows it to the coach if asked. |

Check-in is enough: parents don't sign children out at pick-up (decided 2026-12-21).

## 8. Staff: set the schedule

**Who:** A staff member setting the club schedule.

**Release:** R1

**Requirements:** `FR-EVT-01`, `FR-EVT-02`, `FR-EVT-09`, `FR-EVT-11`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Schedule | The calendar of classes, club nights, tournaments and other events. | Taps “Add event”. |
| 2 | Event details | Type, title, date and time, room, capacity, visibility (public, members only, internal), audience tags, and member and non-member prices, with an option to repeat weekly. | Saves. |
| 3 | Published | The event on the public schedule, the home page and the calendar feed. | Nothing more to do. |
| 4 | Changes | One date or the whole series, open for moving or cancelling. | Saves. |

Until R2, a tournament is entered here as a paid event, and players sign up on its event page.

## 9. Staff: registrations, rosters, and messages

**Who:** Staff and coaches running a class or event.

**Release:** Registrations in R1; coach roster check-in in R3; messaging in R4

**Requirements:** `FR-EDU-03`, `FR-EVT-04`, `FR-COM-06`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Registrations | Who signed up for each event or class, the waitlist, and who gets the next spot. | Opens a class or event. |
| 2 | Roster | Each student, their guardian’s contact, paid or not, and membership status. | Opens today’s session. |
| 3 | Attendance | Who checked in today and who didn’t. | Marks a walk-in or fixes a mistake. |
| 4 | Message | A message addressed to the families of this class, by email or by text to people who opted in. | Writes it and sends. |

## 10. Tournament entry

**Who:** A player, or a parent entering a child.

**Release:** R2

**Requirements:** `FR-TRN-02`, `FR-TRN-03`, `FR-PAY-01`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Tournament page | The full announcement: dates, sections, time control, rounds, bye policy, entry fees, prizes, required memberships and deadline. | Picks a section and can request byes. |
| 2 | Player | Family members on the account. | Picks who is playing. |
| 3 | Eligibility | Rating limits, age or grade, and current US Chess membership checked automatically. Any problem is flagged for the TD. | Continues. |
| 4 | Payment | The right rate: early or late, member or non-member. Then Stripe’s hosted page. | Pays. |
| 5 | Entry list | Their place on the advance entry list. A parent chooses how a child’s name is shown. The TD’s pairing software receives the entry. | Done until the day. |

## 11. Tournament day

**Who:** A player at the event.

**Release:** R2

**Requirements:** `FR-TRN-09`, `FR-TRN-04`

| # | Screen | What they see | What they do |
|---|---|---|---|
| 1 | Arrival | The check-in desk, or the door code on their phone. | Checks in. |
| 2 | Pairings | Each round on the tournament page once the TD confirms it: board, color and opponent. | Finds their board. |
| 3 | Standings | The table, updated after each round. | Checks between rounds. |
| 4 | Results | Final standings and prizes on the tournament page. | Shares the link. |

## Open questions

| # | Question | Status |
|---|---|---|
| 1 | Where do tournament entries go between the Square store closing in R1 and tournaments being built in R2? | Answered 2026-12-17: paid event sign-ups in TCC-OS until R2 (TCC-224). |
| 2 | Are saved cards and monthly billing needed on day one? | Answered 2026-12-17: yes, in R1 (`FR-PAY-09`, Q27). |
| 3 | Signing in: an emailed link, a password, or both? | Answered by the design brief: Google, or a one-time link or code by email. No passwords. |
| 4 | Does class sign-up force a membership into the payment? | Answered by the design brief: no. Classes have member and non-member prices. |
| 5 | Pick-up: must parents check children out, or is check-in enough? `FR-EVT-12` and the brief include check-out but don't say whether it is required. | Answered 2026-12-21: check-in is enough. |
| 6 | Free trial: bookable with no account, as drawn in flow 1, or account first? `FR-MEM-16` says "without joining" but doesn't mention an account. | Answered 2026-12-21: no account and no booking. The free trial is open play, and anyone can come to a first lesson. |
| 7 | Which membership types and prices exist, and is there a family membership? (Q2) | Open: Board, Treasurer |
| 8 | How are classes structured and priced: weekly terms, drop-ins, camps, sibling discounts, refunds? (Q24) | Open: Coaches, Board |

## What happens next

1. The team marks up the flows.
2. The flows are revised from those notes.
3. The team votes on the home page designs (TCC-215).

## Document history

| Date | Change |
|---|---|
| 2026-12-19 | First version, converted from the workflow walkthrough slides of 2026-12-18. |
| 2026-12-19 | Aligned with the design brief: added Renew, split check-in into volunteer check-in and parent drop-off, added releases, member and non-member class prices, the waitlist, pay once or monthly, and the full My account screens. Open questions 3 and 4 answered; Q2 and Q24 added. |
| 2026-12-21 | Linked the design brief. Flow 8 cites `FR-EVT-09` (calendar feed); flow 9 cites `FR-COM-06` (messages to a class's families) in place of `FR-COM-03`. |
| 2026-12-21 | Open questions 5 and 6 answered: no sign-out at pick-up (flow 7), and a free first visit to open play or a first lesson, with no account or booking (flow 1). |
| 2026-12-23 | Flow 1: the email after a first visit links to the club's Google reviews (`FR-CMS-11`). |
