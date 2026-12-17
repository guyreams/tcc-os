# CaissaChess integration notes

What the CaissaChess API offers, how it maps to TCC-OS requirements, and the gaps we have to design around. This is the research output of TCC-120 and an input to the integration ADR (TCC-177).

| | |
|---|---|
| Source | CaissaChess API 1.0.0, OpenAPI 3.1 document, provided by the club on 2026-12-16 |
| Docs | https://caissachess.net/docs/api (opens in a browser only; automated requests get a bot check) |
| Base URL | `https://caissachess.net` |
| Spec file | Not stored in this repository, since it's CaissaChess's material. Ask a maintainer for a copy. |

## Summary

- A JSON REST API with 59 paths: versioned endpoints under `/api/v1`, plus a few public endpoints under `/live-api`.
- It covers everything R2 needs: tournaments, sections, registrations, byes and withdrawals, pairings, standings, prizes, rating-report files, and player lookups.
- Three gaps shape our design: **no webhooks** (we poll), **no sandbox** (we need a test account or throwaway tournaments), and **no idempotency keys** (we must avoid duplicate registrations ourselves).

## Authentication and limits

- **Tokens.** Requests send `Authorization: Bearer cc_live_…`. Tokens are created on CaissaChess's Developer API page.
  - A *personal* token acts as the person who created it.
  - An *account* token acts for the whole account and keeps working when staff change. **TCC-OS should use an account token** (`NFR-OPS-09`).
  - A token reaches only the tournaments its account can reach in the app.
- **Scopes.** `read`; `write` (create, update, check-in); `results` (pairings and results); `admin` (deletes). **TCC-OS needs `read` and `write` only.** TDs pair and enter results in CaissaChess itself. The possible future TD console would also need `results`.
- **Rate limit.** 120 requests per minute per token; HTTP 429 beyond that.
- **Pagination.** List endpoints return `next_cursor`; pass it back as `cursor`.
- **User-Agent.** CaissaChess's bot protection rejects Python's default `Python-urllib` User-Agent with a 403. Always send an explicit one, for example `TCC-OS/1.0`.
- **Errors.** 401 missing or invalid token, 403 insufficient scope, 404 not found or no access, 422 validation failed, 429 rate limited. Error bodies look like `{ "error": { … } }`.

## How the API covers our requirements

| Need | Requirements | Endpoints | Notes |
|---|---|---|---|
| Create a tournament | `FR-TRN-01`, `FR-INT-01` | `POST /api/v1/tournaments`, `PATCH /api/v1/tournaments/{id}`, `POST /api/v1/tournaments/{id}/clone` | Fields include dates, location, number of rounds, rating type (standard, quick, blitz), registration deadline, chief and assistant TD, round times, player limit, US Chess affiliate ID, `publish_to_live`, `allow_unpaid_entry`, and `force_uscf_required`. There are **no entry-fee fields**, so fees stay in TCC-OS. `clone` suits recurring events. |
| Link an existing tournament | `FR-TRN-01` | `GET /api/v1/tournaments` (`updated_since`, `site_id`) | Lists the account's own and shared tournaments. Store the CaissaChess ID on our tournament. |
| Sections | `FR-TRN-01` | `POST /api/v1/tournaments/{id}/sections`, `PATCH` and `DELETE /api/v1/sections/{id}` | Name, maximum rating, time control, number of rounds, pairing rules (US Chess or FIDE), FIDE-rated flags, player limit. **Only an upper rating limit**: minimum-rating, age, and grade rules are checked in TCC-OS (`FR-TRN-02`). |
| Send a registration | `FR-TRN-03` | `POST /api/v1/tournaments/{id}/registrations` | Section, name, US Chess ID, FIDE ID, ratings, email, school, grade, birth year, gender, amount paid, comments, notes. Send it after our payment succeeds and set `paid`. |
| Change a registration | `FR-TRN-03` | `PATCH /api/v1/registrations/{id}` | For example, a section change. |
| Byes and withdrawals | `FR-TRN-02`, `FR-TRN-03` | `POST /api/v1/tournaments/{id}/checkins` | Up to 200 items per call, each with US Chess ID, round, and status (Playing, Withdraw, Full/Half/Zero Point Bye). Items are keyed by US Chess ID; unrated players get a synthetic ID. Needs `write`. Deleting a registration needs `admin`, so **withdraw by status, not by delete**. |
| Pairings, standings, results | `FR-TRN-04`, `FR-TRN-09` | `GET /api/v1/tournaments/{id}/pairings` (by round and section), `GET /api/v1/tournaments/{id}/standings` (with tiebreaks), public `GET /live-api/tournament/{id}` | The public endpoint needs no token for tournaments published to live, which suits round-by-round postings. |
| Upcoming tournaments | `FR-TRN-08` | Public `GET /live-api/tournaments/{accountId}` | |
| Prizes | `FR-TRN-06` | `GET /api/v1/tournaments/{id}/prizes` | Prize setup and calculated winners. |
| Rating-report files | `FR-INT-03` | `GET /api/v1/tournaments/{id}/exports/{kind}`, kinds `uscf`, `swisssys`, `swisssys-players`, `fide-trf`, `pgn`, `players-csv` | Returns file contents in JSON. **There's no endpoint to submit to US Chess**; submission goes through US Chess (TCC-176). |
| Player lookup | `FR-INT-02`, `FR-MEM-13` | `GET /api/v1/players?uscf_id=…&name=…`, `POST /api/v1/tournaments/{id}/ratings/refresh` | Looks up rated players by US Chess ID or name. Verified on 2026-12-16: returns US Chess ID, name, state, standard, quick, and blitz ratings, **US Chess membership expiry** (`expiry_date`, an ISO 8601 date-time), FIDE ID, and titles. It doesn't return TD certification. |
| Club member list | `FR-INT-08` | `GET` and `POST /api/v1/club-members`, `DELETE /api/v1/club-members/{id}` | Name, email, US Chess ID, expiry date, email opt-in, emergency contact. There's no update endpoint: a change is a delete followed by an add. |
| Round notifications | `FR-COM-06` (overlap) | `POST /api/v1/tournaments/{id}/notify` | CaissaChess can email or text players their pairings, results, or standings for a round. Decide in TCC-177 whether TCC-OS or CaissaChess sends these. |

The API also covers teams, tours (grand prix series), forced byes, re-entries, extra games, documents, sharing tournaments between accounts, and advanced pairing workflows. TCC-OS doesn't need these for now.

## Gaps and how we handle them

| Gap | Effect | Approach (to confirm in TCC-177) |
|---|---|---|
| No webhooks | We can't be told when something changes. | Poll. Check the tournament list with `updated_since`, and during an event fetch pairings and standings every few minutes. Even a busy weekend stays far below 120 requests per minute. |
| No idempotency keys | Retrying a timed-out create could register a player twice. | Store CaissaChess's registration ID as soon as we get it. Before retrying a create, list the section's registrations and match on a TCC-OS reference we put in the registration's `notes`. |
| No sandbox | Tests could touch real tournaments (`FR-INT-07`). | Ask CaissaChess for a separate test account. Until then, use test tournaments with `publish_to_live` and `include_in_reports` off, delete them afterwards, and never test against real tournaments. |
| Responses aren't described (generic objects) | We can't generate types from the spec. | Record real responses from test tournaments, with synthetic players, as test fixtures, and write our own types. |
| Registrations carry minors' data (school, grade, birth year, email) | Personal data leaves TCC-OS. | Send only the fields the TD needs, and name CaissaChess in the privacy policy (`NFR-PRV-09`). |

## Proposed split of responsibilities

To confirm with the TDs, and to record in ADR TCC-177:

| Step | System |
|---|---|
| Tournament announcement, registration, entry fees, eligibility checks | TCC-OS |
| Entry list | CaissaChess, filled by TCC-OS |
| Tournament-day check-in, byes, pairings, results, tiebreaks, prizes | CaissaChess |
| Posting pairings, standings, and results on the club site | TCC-OS, reading from CaissaChess |
| Rating-report files | CaissaChess |
| Submitting the event to US Chess | The TD through US Chess, or the US Chess API if it allows (TCC-176) |

To avoid two entry lists, turn off CaissaChess's own online registration (`use_online_registration: false`) for tournaments that register through TCC-OS.

## Future: a TD console in TCC-OS

The club may later let TDs run tournaments entirely from TCC-OS (`FR-TRN-11` to `FR-TRN-14`, TCC-200 to TCC-205). This isn't scheduled. The API supports it, using CaissaChess's own pairing engine:

| Task | Endpoints |
|---|---|
| Pair a round | `POST /api/v1/tournaments/{id}/rounds`, or the draft flow through `POST /api/v1/tournaments/{id}/actions/{action}`: `pairings-preview`, `pairings-draft-save`, `pairings-draft-confirm`, `pairings-draft-confirm-all`, `pairings-draft-cancel` |
| Undo a round | `DELETE /api/v1/tournaments/{id}/rounds`, or the `round-rollback` action |
| Adjust boards | `POST /api/v1/pairings/{id}/board`, `POST /api/v1/pairings/swap`, `POST /api/v1/pairings/{id}/substitute`, `DELETE /api/v1/pairings/{id}`, and the `board-add` and `starting-board-adjust` actions |
| Byes and withdrawals | `POST /api/v1/tournaments/{id}/checkins`; `GET`, `POST`, and `DELETE` on `/api/v1/tournaments/{id}/forced-byes` |
| Results | `POST /api/v1/pairings/{id}/result`: win, loss, draw, forfeit win or loss, or empty, with split scores and double-round patterns |
| Standings and prizes | `GET /api/v1/tournaments/{id}/standings`, `POST /api/v1/tournaments/{id}/prizes/calculate`, `POST /api/v1/tournaments/{id}/prizes/publish` |
| Round notifications | `POST /api/v1/tournaments/{id}/notify` |
| Rating-report files | `GET /api/v1/tournaments/{id}/exports/{kind}` |

Design points for the TD console ADR (TCC-201):

- **Token scope.** The app's token would need `results` as well as `read` and `write`, but still not `admin`.
- **Who did what.** With an account token, CaissaChess records every action as the club account, so TCC-OS's audit log must name the TD. The alternative is for each TD to connect their own personal token: CaissaChess then credits the TD, but the token stops working when they leave.
- **Edits in two places.** TDs may still open CaissaChess directly. Re-read before every change, and never overwrite a change made there (`FR-INT-09`).
- **Less formal endpoints.** The advanced workflow actions use the app's internal field names (camelCase) and are documented less formally, so expect them to change more often than the main endpoints.
- **Venue internet.** Tournament day depends on the venue's internet connection, for TCC-OS and CaissaChess alike.

## Token handling

- Use an **account** token with only the **`read` and `write`** scopes, plus `results` if the TD console is built. TCC-OS never needs `admin`.
- Local development: put it in the git-ignored `.env` file as `CAISSACHESS_API_TOKEN`. Deployed environments: GCP Secret Manager.
- Never paste it into chat, issues, pull requests, logs, or screenshots. If it's exposed, revoke it on CaissaChess's Developer API page and create a new one.

## What the club's token can do

Checked on 2026-12-16 with read-only calls (`GET /api/v1/me` and one player lookup):

- It's an **account** token, as recommended.
- It has **all four scopes** (`read`, `write`, `results`, `admin`). That's more than TCC-OS needs, so before TCC-OS is deployed, create a separate account token with only `read` and `write` for it (`NFR-SEC-08`).

## What this means for US Chess

The player lookup covers what tournament registration needs from US Chess: ratings and current membership. R2 doesn't have to wait for US Chess API access. The US Chess API (TCC-176) is still needed for TD certification (`FR-VOL-04`), submitting rating reports and reading rated results (`FR-INT-03`), selling US Chess memberships (`FR-INT-04`), and Tournament Life Announcements (`FR-TRN-10`).

## Still to confirm

1. Can CaissaChess provide a separate test account?
2. Do the TDs agree to the split above, including turning off CaissaChess's own registration?
