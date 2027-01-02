# 50% Roadmap (Mid-Project Review)

This roadmap covers the first half of MediCore, aiming for a working version ready to show our teachers at the mid-project review. Instead of showing only diagrams and empty tables, every teammate shows real screens connected to PostgreSQL, plus unit tests for their main rules.

One note about the interface: the proposal PDF planned a terminal menu only, while we plan to add a Java desktop GUI (JavaFX recommended, or Swing if the team wants fewer dependencies) so the demo is easier to see and walk through in class. This is still a desktop app, not a public web portal. Confirm the GUI choice (along with the C#/.NET to Java change) with Sabrina Islam first. Keep screen code separate from `service/` so business rules work the same regardless of UI library.

## How the work splits in half

First 50% (covered here):
- Shared build setup, database connection helper, and base GUI window with login and menu navigation
- All four migration folders (`V01x` to `V04x`) and basic fictional seed data
- Working first half of every module (M1 to M6) with screens connected to PostgreSQL
- Unit tests for the main rules in each track
- A live demo where all four members present their own working screens

Second 50% (after the mid-project review):
- Track A: editing/deactivating accounts, changing roles, basic admin summary reports reading totals from M1-M5, connecting the remaining screens
- Track B: admit and discharge in one database transaction (prevent double-booking an occupied bed, free bed on discharge), patient edit screen, duplicate warnings, patient profile view
- Track C: reschedule and cancel appointments, full visit history screen, prescriptions form, doctor button to request a lab test, patient booking screen
- Track D: confirm and lock lab results, record full/partial payments with overpayment and negative checks, invoice status updates, receipt view, summary totals for admin reports
- Everyone: full-flow tests covering Use Cases A, B, and C, bug fixes, updated report and slides, final demo

## GUI plan for the first half

Keep the layout plain and similar across all screens (same colors, font, button positions, and table style). Do not spend too long making it fancy; teachers care that it works cleanly and saves data.

Track A builds one shared shell window in `app/` and `common/ui/`:
- Login screen (username, password, readable error message on bad login)
- Main window with a side menu showing only the buttons for the logged-in role
- Content area where each track places its own screen panel/view
- Shared helper for alert dialogs and input error labels

For the folder layout, keep existing `cli/` folders if we keep a quick terminal mode, or add a `gui/` subfolder inside each module once the team picks JavaFX or Swing. Either way, screens only call `service/` classes and never run SQL directly.

## First steps together

Before splitting off to code, do one quick call to:
- Pick one JDK version, Maven, PostgreSQL driver, jBCrypt, JUnit 5, and JavaFX vs Swing
- Message Sabrina Islam to confirm Java and the desktop GUI
- Turn on branch protection on `main` and `develop`
- Agree on the shared service interfaces and `V01x` to `V04x` table fields

## Work for each contributor

### Track A: Md Sameer Abdullah (240042107, @Sameer-Abdullah-1117)

To build:
- Maven (or Gradle) build file, `.env` loader, database connection helper, custom exceptions, and shared service interfaces
- `V01x` tables and `01_access` fictional demo accounts (stored with BCrypt hashes)
- Login and permission check services
- GUI login screen rejecting wrong passwords and inactive accounts
- Main window with a side menu that changes by role, connected to each track's finished views
- Admin screens to list accounts and create a new staff account
- Tests for password hashing, login checks, and denied permissions

To show in the demo:
- Log in with a wrong password (blocked with clear error)
- Log in as Admin, show the staff list, and add a fictional user
- Log in as a different role and show that admin buttons disappear and admin actions stay blocked in service code

### Track B: Md Mustakim Mahfuj (240042155, @M-mahfuj321)

To build:
- ER diagram draft in `docs/diagrams/`
- `V02x` tables and `02_patient` fictional seeds (include a priority tie)
- Patient model, repository, service, and `PatientLookupService` for Tracks C and D
- GUI screens to register a patient, search/view patients, and check bed statuses (`AVAILABLE`, `OCCUPIED`, `MAINTENANCE`)
- Emergency intake form where a nurse chooses the priority manually
- Waiting queue screen ordered by priority and then arrival time
- Tests for invalid inputs, priority sorting, and ordering ties by arrival time

To show in the demo:
- Register a new fictional patient and find them in the search table
- Show bed availability status list
- Add an emergency case with the same priority as an existing waiting case and show the queue puts the earlier arrival first

### Track C: Md. Rakibul Hasan Shuvo (240042108, @Rakib4266)

To build:
- `V03x` tables and `03_clinical` fictional doctor, schedule, and appointment seeds
- Doctor schedule view logic and appointment booking logic with overlap check
- GUI screens for doctor schedules, booking an appointment (showing overlap error live), and listing/filtering appointments
- Basic visit record screen linked to patient and appointment
- Service rule stopping Receptionists from editing visit notes
- Tests for overlapping times, touching boundaries, and blocked non-doctor edits

To show in the demo:
- View a doctor's schedule and book a fictional patient
- Try booking the exact same time slot again (rejected with readable message)
- Save a basic visit note as Doctor, then show Receptionist is blocked from editing it

### Track D: Md. Fahad Rahman (240042123, @ifahad2k)

To build:
- `V04x` tables and `04_lab_billing` fictional seeds (tests with fees, pending orders, sample invoice)
- Lab test catalog view and lab order creation logic (`PENDING` status) linked to a visit record
- GUI pending lab worklist table and enter-result form saving results to PostgreSQL
- Basic itemized invoice view calculating totals and balance with `BigDecimal`
- Tests for lab order status updates and invoice total math

To show in the demo:
- Open the pending lab worklist and enter a result for a waiting test order
- Show an invoice with charges from a visit and lab test and show the total adds up accurately
- Close and reopen the app to confirm the result and invoice stayed in PostgreSQL

## Demo order in front of teachers (about 8-10 minutes)

1. Sameer (2 min): short intro, show login screen failing on a bad password, then log in as Admin and show staff account list.
2. Mustakim (2 min): log in as Receptionist/Nurse, register a patient, show beds, add an emergency case, show queue sorting.
3. Rakibul (2 min): view doctor schedule, book an appointment, trigger an overlap rejection, log in as Doctor and save a basic visit note.
4. Fahad (2 min): log in as Lab Tech and enter a result from the pending list, then log in as Cashier and show the itemized invoice total.
5. Quick finish (1-2 min): restart the app to prove PostgreSQL saved the records, run JUnit tests, and briefly mention what is planned for the second half (admit/discharge, confirm/lock results, payments/receipts, prescriptions, admin reports, patient menu, full-flow tests).

## Rules to keep us moving

- Agree on the shared interfaces and database tables early so nobody waits on another person's code.
- If another track's real service is not finished yet, test your screen and service with a simple fake object until Track A connects everything together.
- Finish working screens and tests before spending time on styling or icons.
- Merge small PRs into `develop` as each piece finishes using the review rotation in `docs/WORK_DISTRIBUTION.md`, then merge `develop` into `main` and tag `mid-review` once the demo run passes.
