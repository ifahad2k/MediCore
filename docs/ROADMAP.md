# 50% Roadmap (Mid-Project Review, Jan 3-9, 2027)

We want to finish the first half of MediCore in one week (Sunday, Jan 3 to Saturday, Jan 9, 2027) so we have a working version ready to show our teachers. Instead of showing only diagrams and empty tables, every teammate will show real screens connected to PostgreSQL, plus unit tests for their main rules.

One note about the interface: the proposal PDF planned a terminal menu only, while we plan to add a Java desktop GUI (JavaFX recommended, or Swing if the team wants fewer dependencies) so the demo is easier to see and walk through in class. This is still a desktop app, not a public web portal. Confirm the GUI choice (along with the C#/.NET to Java change) with Sabrina Islam right away on Day 1. Keep screen code separate from `service/` so business rules work the same regardless of UI library.

## How the work splits in half

First 50% (this week, Jan 3-9, 2027):
- Shared build setup, database connection helper, and base GUI window with login and menu navigation
- All four migration folders (`V01x` to `V04x`) and basic fictional seed data
- Working first half of every module (M1 to M6) with screens connected to PostgreSQL
- Unit tests for the main rules in each track
- A live demo where all four members present their own working screens

Second 50% (after this week):
- Track A: editing/deactivating accounts, changing roles, basic admin summary reports reading totals from M1-M5, connecting the remaining screens
- Track B: admit and discharge in one database transaction (prevent double-booking an occupied bed, free bed on discharge), patient edit screen, duplicate warnings, patient profile view
- Track C: reschedule and cancel appointments, full visit history screen, prescriptions form, doctor button to request a lab test, patient booking screen
- Track D: confirm and lock lab results, record full/partial payments with overpayment and negative checks, invoice status updates, receipt view, summary totals for admin reports
- Everyone: full-flow tests covering Use Cases A, B, and C, bug fixes, updated report and slides, final demo

## GUI plan for this week

Keep the layout plain and similar across all screens (same colors, font, button positions, and table style). Do not spend days making it fancy; teachers care that it works cleanly and saves data.

Track A builds one shared shell window in `app/` and `common/ui/`:
- Login screen (username, password, readable error message on bad login)
- Main window with a side menu showing only the buttons for the logged-in role
- Content area where each track places its own screen panel/view
- Shared helper for alert dialogs and input error labels

For the folder layout, keep existing `cli/` folders if we keep a quick terminal mode, or add a `gui/` subfolder inside each module once the team picks JavaFX or Swing on Day 1. Either way, screens only call `service/` classes and never run SQL directly.

## 7-day schedule (Jan 3-9, 2027)

| Day | Track A: Sameer (@Sameer-Abdullah-1117) | Track B: Mustakim (@M-mahfuj321) | Track C: Rakibul (@Rakib4266) | Track D: Fahad (@ifahad2k) |
| --- | --- | --- | --- | --- |
| Day 1 (Sun, Jan 3) | Run 15-min team call to pick JDK version, Maven, PostgreSQL driver, jBCrypt, JUnit 5, and JavaFX vs Swing; message Sabrina Islam to confirm Java and GUI; turn on branch protection; add build file | Draw ER diagram draft; finalize fields for patient, bed, emergency case, and admission | Finalize fields for doctor, schedule, appointment, visit record, and prescription | Finalize fields for lab test catalog, lab order, lab result, invoice, invoice item, and payment |
| Day 2 (Mon, Jan 4) | Add `.env` loader, DB helper, custom exceptions, and shared service interfaces; create `V01x` tables and `01_access` demo accounts | Create `V02x` tables and `02_patient` fictional seeds (include a priority tie); agree `PatientLookupService` | Create `V03x` tables and `03_clinical` fictional seeds (doctors, schedules, sample appointments) | Create `V04x` tables and `04_lab_billing` fictional seeds (tests with fees, pending orders, sample invoice) |
| Day 3 (Tue, Jan 5) | Build BCrypt login service and permission check helper; start GUI login window | Build patient model, repository, and service (register, search, view) | Build doctor and schedule view logic; build appointment booking logic with overlap check | Build lab test catalog and lab order creation logic (`PENDING` status) |
| Day 4 (Wed, Jan 6) | Finish GUI login screen and main window with a side menu that changes by role; connect login to PostgreSQL | Build GUI screens for patient registration, search table, and patient detail view | Build GUI screens for doctor schedule view and book-appointment form (show overlap error live) | Build lab technician pending worklist screen (table of `PENDING` orders) and enter-result form |
| Day 5 (Thu, Jan 7) | Build Admin screens to list users and create a new staff account (BCrypt hash saved) | Build bed list GUI screen (`AVAILABLE`, `OCCUPIED`, `MAINTENANCE`), emergency intake form, and sorted waiting queue screen | Build appointment list screen (filter by doctor/date/patient), basic visit note form, and block non-doctors inside the service | Build invoice creation logic using `BigDecimal`, itemized invoice view screen, and save lab results to PostgreSQL |
| Day 6 (Fri, Jan 8) | Connect all finished track views into the main GUI window; write login and permission tests; merge reviewed PRs into `develop` | Write patient validation, priority sorting, and arrival-time tie tests; open PRs and review Track A | Write overlap, touching-boundary, and blocked edit tests; open PRs and review Track B | Write lab status and invoice total math tests; open PRs and review Track C |
| Day 7 (Sat, Jan 9) | Practice the full demo together, fix integration bugs, merge `develop` into `main`, tag `mid-review` | Check that patient/emergency data stays saved after closing the app; prepare own demo part | Check booking conflicts and blocked edits; prepare own demo part | Check that lab results and invoice totals stay saved; prepare own demo part |

## What each contributor shows at the 50% review

### Track A: Md Sameer Abdullah (240042107)

What should be done:
- Working Maven (or Gradle) build and database connection setup
- `V01x` tables and demo accounts (stored with BCrypt hashes)
- GUI login screen rejecting wrong passwords and inactive accounts
- Main window switching side menu buttons based on role
- Admin screens to list accounts and create a new staff account
- Tests for password hashing, login checks, and denied permissions

What to demo:
- Log in with a wrong password (blocked with clear error)
- Log in as Admin, show the staff list, and add a fictional user
- Log in as a different role and show that admin buttons disappear and admin actions stay blocked in service code

### Track B: Md Mustakim Mahfuj (240042155)

What should be done:
- `V02x` tables, fictional seeds, and ER diagram in `docs/diagrams/`
- `PatientLookupService` ready for Tracks C and D
- GUI screens to register a patient, search/view patients, and check bed statuses
- Emergency intake form where a nurse chooses the priority manually
- Waiting queue screen ordered by priority and then arrival time
- Tests for invalid inputs, priority sorting, and ordering ties by arrival time

What to demo:
- Register a new fictional patient and find them in the search table
- Show bed availability status list
- Add an emergency case with the same priority as an existing waiting case and show the queue puts the earlier arrival first

### Track C: Md. Rakibul Hasan Shuvo (240042108)

What should be done:
- `V03x` tables and fictional doctor/schedule seeds
- GUI screens for doctor schedules, booking an appointment, and listing/filtering appointments
- Overlap rejection in the appointment service
- Basic visit record screen linked to patient and appointment
- Service rule stopping Receptionists from editing visit notes
- Tests for overlapping times, touching boundaries, and blocked non-doctor edits

What to demo:
- View a doctor's schedule and book a fictional patient
- Try booking the exact same time slot again (rejected with readable message)
- Save a basic visit note as Doctor, then show Receptionist is blocked from editing it

### Track D: Md. Fahad Rahman (240042123)

What should be done:
- `V04x` tables and fictional lab/invoice seeds
- Lab test catalog view and lab order creation logic linked to a visit record
- GUI pending lab worklist table and enter-result form
- Basic itemized invoice view calculating totals and balance with `BigDecimal`
- Tests for lab order status updates and invoice total math

What to demo:
- Open the pending lab worklist and enter a result for a waiting test order
- Show an invoice with charges from a visit and lab test and show the total adds up accurately
- Close and reopen the app to confirm the result and invoice stayed in PostgreSQL

## Demo order in front of teachers (about 8-10 minutes)

1. Sameer (2 min): short intro, show login screen failing on a bad password, then log in as Admin and show staff account list.
2. Mustakim (2 min): log in as Receptionist/Nurse, register a patient, show beds, add an emergency case, show queue sorting.
3. Rakibul (2 min): view doctor schedule, book an appointment, trigger an overlap rejection, log in as Doctor and save a basic visit note.
4. Fahad (2 min): log in as Lab Tech and enter a result from the pending list, then log in as Cashier and show the itemized invoice total.
5. Quick finish (1-2 min): restart the app to prove PostgreSQL saved the records, run JUnit tests, and briefly mention what is planned for the second half (admit/discharge, confirm/lock results, payments/receipts, prescriptions, admin reports, patient menu, full-flow tests).

## Rules for finishing in one week

- Freeze the shared interfaces and database tables by the end of Day 2 so nobody waits on another person's code.
- If another track's real service is not finished yet, test your screen and service with a simple fake object until Day 6 when Track A connects everything together.
- Finish working screens and tests before spending time on styling or icons.
- Merge small PRs into `develop` daily using the review rotation in `docs/WORK_DISTRIBUTION.md` instead of saving everything for Day 6.
