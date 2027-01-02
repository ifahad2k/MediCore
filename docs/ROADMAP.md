# 50% Roadmap (Mid-Project Review)

This document defines the first half of MediCore (50% milestone), targeting a working terminal UI (TUI) version backed by PostgreSQL with unit tests for the main rules in each module.

The interface is terminal-only (no JavaFX, Swing, or web portal), matching the proposal PDF. The team selects one Java TUI option at startup: Lanterna, JLine 3, or plain `Scanner` with formatted tables. All terminal code stays inside each module's `cli/` folder, separate from `service/`.

## Split of work

First 50% (covered by this document):
- Build setup, database connection helper, and shared TUI shell with login and role-filtered menu routing
- Migrations in `V01x` to `V04x` and basic fictional seed data
- Core first half of Modules 1 to 6 with TUI screens connected to PostgreSQL
- Unit tests for the main rules in each track
- Mid-project demonstration covering all four tracks

Second 50% (after the mid-project review):
- Track A: account editing and deactivation, role changes, basic admin summary reports reading totals from M1-M5, and final screen routing
- Track B: admit and discharge transactions (preventing double-booking of an occupied bed and releasing the bed on discharge), patient editing, duplicate warnings, and patient profile view
- Track C: appointment rescheduling and cancellation, full visit history view, prescriptions, doctor lab-order requests, and patient booking menu
- Track D: lab result confirmation and locking, full and partial payment recording with overpayment and negative-value checks, invoice status updates, receipt printing, and billing summary totals for admin reports
- All tracks: integration tests for Use Cases A, B, and C, bug fixes, final report and slides, and final demonstration

## TUI scope for the first half

Keep table layouts, prompts, navigation keys, and back/exit options uniform across modules. Focus on correct behavior and saving to PostgreSQL before terminal formatting tweaks.

Shared shell in `app/` and `common/ui/` (Track A):
- Login prompt (username, masked or hidden password where supported, error message on failed login)
- Main menu displaying only options allowed for the logged-in role
- Shared screen interface so each track keeps its own screens inside `cli/`
- Helpers for table output, input validation errors, and confirmation prompts

Screens in `cli/` call `service/` classes only and do not run SQL directly.

## Initial setup tasks

Complete these before module implementation:
- Agree on one JDK version, Maven, PostgreSQL JDBC driver, jBCrypt, JUnit 5, and the TUI library (Lanterna, JLine 3, or `Scanner`)
- Confirm the C#/.NET to Java change with Sabrina Islam
- Enable branch protection on `main` and `develop`
- Confirm shared service interfaces and `V01x` to `V04x` table fields

## Work by track

### Track A: Md Sameer Abdullah (240042107, @Sameer-Abdullah-1117)

Work:
- Maven (or Gradle) build file, `.env` loader, database connection helper, shared exceptions, and shared service interfaces
- `V01x` tables and `01_access` fictional demo accounts with BCrypt password hashes
- Login and permission check services
- TUI login screen rejecting wrong passwords and inactive accounts
- Role-filtered main menu connected to each track's screens
- Admin TUI screens to list accounts and create a staff account
- Tests for password hashing, login checks, and denied permissions

Mid-project review items:
- Failed login with an invalid password
- Admin account listing and creating a fictional staff account
- Logging in as a non-admin role to show restricted menu options and blocked service calls

### Track B: Md Mustakim Mahfuj (240042155, @M-mahfuj321)

Work:
- ER diagram draft in `docs/diagrams/`
- `V02x` tables and `02_patient` fictional seeds (including a priority tie case)
- Patient model, repository, service, and `PatientLookupService` for Tracks C and D
- TUI screens for patient registration, search/view, and bed status (`AVAILABLE`, `OCCUPIED`, `MAINTENANCE`)
- Emergency intake prompt where a nurse assigns priority manually
- Waiting queue view ordered by priority and then arrival time
- Tests for invalid inputs, priority sorting, and arrival-time ordering on ties

Mid-project review items:
- Registering a fictional patient and locating the record through search
- Displaying bed availability statuses
- Adding an emergency case with the same priority as an existing case and verifying earlier arrival appears first

### Track C: Md. Rakibul Hasan Shuvo (240042108, @Rakib4266)

Work:
- `V03x` tables and `03_clinical` fictional doctor, schedule, and appointment seeds
- Doctor schedule lookup and appointment booking logic with overlap rejection
- TUI screens for doctor schedules, booking an appointment, and listing/filtering appointments
- Basic visit record entry linked to a patient and appointment
- Service rule blocking non-doctors (such as Receptionists) from editing visit notes
- Tests for overlapping slots, touching boundaries, and blocked non-doctor edits

Mid-project review items:
- Viewing a doctor's schedule and booking a fictional patient
- Attempting to book an overlapping slot and showing the rejection message
- Saving a basic visit note as Doctor and confirming Receptionist edits are blocked

### Track D: Md. Fahad Rahman (240042123, @ifahad2k)

Work:
- `V04x` tables and `04_lab_billing` fictional seeds (tests with fees, pending orders, sample invoice)
- Lab test catalog view and lab order creation logic (`PENDING` status) linked to a visit record
- TUI pending lab worklist and result entry screen saving to PostgreSQL
- Basic itemized invoice view computing totals and balance with `BigDecimal`
- Tests for lab order status updates and invoice total math

Mid-project review items:
- Opening the pending lab worklist and recording a result for a pending order
- Displaying an invoice with visit and lab charges and verifying accurate totals
- Restarting the application to confirm results and invoices remain saved in PostgreSQL

## Mid-project review sequence (8-10 minutes)

1. Sameer (2 min): login failure check, Admin login, and staff account list
2. Mustakim (2 min): patient registration, bed status table, emergency intake, and sorted waiting queue
3. Rakibul (2 min): doctor schedule, appointment booking, overlap rejection, and basic visit note
4. Fahad (2 min): pending lab worklist, result entry, and itemized invoice total
5. Closing (1-2 min): application restart showing saved PostgreSQL records, JUnit test run, and summary of second-half scope

## Integration notes

- Finalize shared service interfaces and table definitions before parallel module work.
- Use simple fake implementations of neighboring services in tests until Track A connects all modules in `app/`.
- Merge completed tasks into `develop` via pull requests following the review rotation in `docs/WORK_DISTRIBUTION.md`, then merge `develop` into `main` and tag `mid-review` after review checks pass.
