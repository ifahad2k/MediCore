# 50% Roadmap (Mid-Project Review)

This document defines the first half of MediCore (50% milestone), targeting a working terminal UI (TUI) version backed by PostgreSQL with unit tests for the main rules in each module.

The interface is terminal-only (no JavaFX, Swing, or web portal), matching the proposal PDF. The team selects one Java TUI option at startup: Lanterna, JLine 3, or plain `Scanner` with formatted tables. All terminal code stays inside each module's `cli/` folder, separate from `service/`.

## Split of work

First 50% (covered by this document):
- Build setup, database connection helper, basic CI test check, and shared TUI shell with login and role-filtered menu routing
- Migrations in `V01x` to `V04x` and basic fictional seed data
- Four TUI screens per track connected to PostgreSQL across Modules 1 to 6
- Unit tests for the main rules in each track
- Mid-project demonstration covering all four tracks

Second 50% (after the mid-project review):
- Track A: account editing and deactivation, role changes, basic admin summary reports reading totals from M1-M5, and connecting the remaining screens
- Track B: admit and discharge transactions (preventing double-booking of an occupied bed and releasing the bed on discharge), patient editing, duplicate warnings, and patient profile view
- Track C: appointment rescheduling and cancellation, full visit history view, prescriptions, doctor lab-order option inside the visit screen, and patient booking menu
- Track D: lab result confirmation and locking, full and partial payment recording with overpayment and negative-value checks, invoice status updates, receipt printing, and billing summary totals for admin reports
- All tracks: integration tests for Use Cases A, B, and C, bug fixes, final report and slides, and final demonstration

## TUI scope for the first half

Keep table layouts, prompts, navigation keys, and back/exit options uniform across modules. Focus on correct behavior and saving to PostgreSQL before terminal formatting tweaks.

Shared shell in `app/` and `common/ui/` (Track A):
- Login prompt (username, masked or hidden password where supported, error message on failed login)
- Main menu displaying only options allowed for the logged-in role
- Simple screen interface so each track registers its own screens from `cli/`

Each track builds its own prompts and table printing helpers inside its module's `cli/` package (or reuses Track A's basic shared helpers once ready). Screens in `cli/` call `service/` classes only and do not run SQL directly.

## Initial setup tasks

Complete these before module implementation:
- Agree on one JDK version, Maven, PostgreSQL JDBC driver, jBCrypt, JUnit 5, and the TUI library (Lanterna, JLine 3, or `Scanner`)
- Confirm the C#/.NET to Java change with Sabrina Islam
- Enable branch protection on `main` and `develop`
- Confirm shared service interfaces and `V01x` to `V04x` table fields

## Workload balance summary (first 50%)

| Track | Tables and seeds | First-half TUI screens | Core logic and tests | Shared task |
| --- | --- | --- | --- | --- |
| A | 4 tables (`V01x`) | 4: login, role-filtered main menu, list accounts, create staff account | BCrypt login, permission checks, denied-access tests | Maven build file, `.env` loader, DB helper, shared exceptions |
| B | 4 tables (`V02x`) | 4: register patient, search/view patient, bed status list, emergency intake and queue | Unique patient code, `PatientLookupService`, priority/arrival queue sorting and tie tests | ER diagram in `docs/diagrams/` |
| C | 5 tables (`V03x`) | 4: doctor schedule view, book appointment, list/filter appointments, basic visit note entry | Overlap detection, touching-boundary tests, Receptionist edit-block check | Class diagram in `docs/diagrams/` |
| D | 6 tables (`V04x`) | 4: lab catalog and create order, pending worklist and result entry, create invoice, itemized invoice view | Lab status rules, `BigDecimal` invoice/balance math, duplicate-charge and invalid-amount checks | CI build/test check (`.github/workflows/`) and `README.md` run steps |

## Work by track

### Track A: Md Sameer Abdullah (240042107, @Sameer-Abdullah-1117)

Work:
- Maven (or Gradle) build file, `.env` loader, database connection helper, shared exceptions, and `common/ui/` screen interface
- `V01x` tables and `01_access` fictional demo accounts with BCrypt password hashes
- Login and permission check services (`AccessControlService`)
- TUI login screen rejecting wrong passwords and inactive accounts, plus role-filtered main menu shell
- Admin TUI screens to list accounts and create a staff account
- Tests for password hashing, login checks, inactive accounts, and denied permissions

Mid-project review items:
- Failed login with an invalid password
- Admin account listing and creating a fictional staff account
- Logging in as a non-admin role to show restricted menu options and blocked service calls

### Track B: Md Mustakim Mahfuj (240042155, @M-mahfuj321)

Work:
- ER diagram in `docs/diagrams/`
- `V02x` tables and `02_patient` fictional seeds (including a priority tie case)
- Patient model, repository, service, and `PatientLookupService` for Tracks C and D
- TUI screens for patient registration, search/view, bed status (`AVAILABLE`, `OCCUPIED`, `MAINTENANCE`), and emergency intake (manual nurse-assigned priority) with waiting queue ordered by priority then arrival time
- Tests for invalid inputs, priority sorting, and arrival-time ordering on ties

Mid-project review items:
- Registering a fictional patient and locating the record through search
- Displaying bed availability statuses
- Adding an emergency case with the same priority as an existing case and verifying earlier arrival appears first

### Track C: Md. Rakibul Hasan Shuvo (240042108, @Rakib4266)

Work:
- Class diagram in `docs/diagrams/`
- `V03x` tables and `03_clinical` fictional doctor, schedule, and appointment seeds
- Doctor schedule lookup and appointment booking logic with overlap rejection
- TUI screens for doctor schedules, booking an appointment, listing/filtering appointments, and basic visit record entry linked to patient and appointment
- Service rule blocking non-doctors (such as Receptionists) from editing visit notes
- Tests for overlapping slots, touching boundaries, and blocked non-doctor edits

Mid-project review items:
- Viewing a doctor's schedule and booking a fictional patient
- Attempting to book an overlapping slot and showing the rejection message
- Saving a basic visit note as Doctor and confirming Receptionist edits are blocked

### Track D: Md. Fahad Rahman (240042123, @ifahad2k)

Work:
- CI build/test workflow (`.github/workflows/`, reviewed with Track A) and run instructions in `README.md` once the build file is added
- `V04x` tables and `04_lab_billing` fictional seeds (tests with fees, pending orders, sample invoice)
- TUI screens for lab test catalog and creating a lab order (`PENDING`), pending lab worklist and entering a result (saving to PostgreSQL), creating an invoice from visit/lab charges, and itemized invoice view
- `BigDecimal` invoice total and balance calculation, plus guard against billing the same visit or lab order twice
- Tests for lab order status updates, `BigDecimal` totals, duplicate-charge rejection, and invalid/zero amounts

Mid-project review items:
- Creating a lab order from the catalog and recording a result from the pending worklist
- Creating/displaying an invoice with visit and lab charges and verifying accurate totals
- Restarting the application to confirm results and invoices remain saved in PostgreSQL

## Mid-project review sequence (8-10 minutes)

1. Sameer (2 min): login failure check, Admin login, and staff account list
2. Mustakim (2 min): patient registration, bed status table, emergency intake, and sorted waiting queue
3. Rakibul (2 min): doctor schedule, appointment booking, overlap rejection, and basic visit note
4. Fahad (2 min): create lab order, enter result in pending worklist, and create/show itemized invoice total
5. Closing (1-2 min): application restart showing saved PostgreSQL records, JUnit test run, and summary of second-half scope

## Integration notes

- Finalize shared service interfaces and table definitions before parallel module work.
- Use simple fake implementations of neighboring services in tests until all modules are connected through `app/`.
- Merge completed tasks into `develop` via pull requests following the review rotation in `docs/WORK_DISTRIBUTION.md`, then merge `develop` into `main` and tag `mid-review` after review checks pass.
