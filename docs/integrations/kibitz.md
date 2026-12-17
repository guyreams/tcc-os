# Kibitz integration notes

Based on a read of the [Kibitz repository](https://github.com/avienu/kibitz) at commit `46009f1` (2026-08-19). Kibitz is maintained by one of the club's organizers, so its side of this can change; this records what exists today.

## What Kibitz is today

| | |
|---|---|
| Form | A desktop app (Tauri: Rust with a web front end) for macOS, Windows, and Linux (v0.1.2; the Windows installer is not yet signed). |
| Data | A local SQLite database on the user's machine. |
| Server, accounts, web API | None. kibitzchess.org is a static site with downloads and the user guide. Cloud sync is listed as deferred in its roadmap. |
| Command line | `kibitz-cli` can import PGN, sync a Lichess or Chess.com user, export PGN, annotate a game, explain a position, and print a player profile or opening fingerprint as JSON. |
| Licenses | `crates/*` (the explanation engine and profile logic) are BSD-3-Clause. `app/`, which includes the database layer and `kibitz-cli`, is GPL-3.0, and the app layer depends on the chessground board, which is GPL. TCC-OS is MIT. |

## What this means for TCC-OS

The planning call described members submitting games that "go into Kibitz", with a magic link back, and a single sign-on from a TCC-OS profile into Kibitz. Kibitz has nothing to sign in to today, so there are two routes.

### Route 1: file exchange (works with Kibitz as it is)

| TCC-OS provides | Kibitz feature that uses it | Requirement |
|---|---|---|
| PGN of a member's games, and of each club event, with Event, Round, Date, Elo, and FIDE ID tags | PGN import with provenance; event crosstables are built from the Round tag | `FR-GAM-03` |
| An identity map: each member's name forms and online handles as one group | Alias groups, which merge "O'Connor, Shawn" with an online handle so profile and prep see one player | `FR-GAM-04` |
| Members' Chess.com and Lichess handles | Lichess and Chess.com account sync | `FR-MEM-15` |
| Head-to-head and event history | Opponent prep and fingerprinting | `FR-GAM-02` |

Kibitz needs one small addition for this: importing the identity map file as alias groups. Everything else exists.

### Route 2: Kibitz on a server (new work in Kibitz)

A job runs `kibitz-cli` against a club database in its own container: annotate a submitted game, build a profile or a prep sheet, and return JSON or annotated PGN. TCC-OS stores the result and shows it to the member behind their normal sign-in (`FR-GAM-05`). No separate Kibitz login is needed.

Things to settle first:

- **License.** Running the GPL command-line tool as a separate process keeps TCC-OS's MIT code separate. Linking the GPL database layer into TCC-OS would not. The BSD crates can be used directly. Get this confirmed before building.
- **Languages.** Kibitz is Rust and TCC-OS is TypeScript, so the boundary is a process or a small service, not a shared library. The BSD crates could also be compiled to WebAssembly for in-browser explanations.
- **Engine use.** Static explanation needs no engine. Full analysis runs Stockfish, which costs compute on a server sized for a small club.
- **Minors.** A minor's games and profile are shown only as their guardian allows (`NFR-PRV-03`).

## Recommendation

Build Route 1 in release R2b. Treat Route 2 as open question Q30.
