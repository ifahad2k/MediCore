# Work distribution

Four tracks own separate feature areas. All tracks share `docs/` and `src/test/java/com/medicore/integration/`. Track A coordinates `.github/` and root files. `.github/CODEOWNERS` holds the real GitHub usernames.

| Track | Owner | Folders | Modules |
| --- | --- | --- | --- |
| A | Md Sameer Abdullah (240042107), @Sameer-Abdullah-1117 | `app/`, `common/`, `access/`, `src/test/java/com/medicore/access/`, `db/migrations/V01x_access/`, `db/seeds/01_access/` | Shared setup; Module 6 Access and Admin |
| B | Md Mustakim Mahfuj (240042155), @M-mahfuj321 | `patient/`, `src/test/java/com/medicore/patient/`, `db/migrations/V02x_patient/`, `db/seeds/02_patient/` | Module 1 Patient, Emergency and Beds |
| C | Md. Rakibul Hasan Shuvo (240042108), @Rakib4266 | `scheduling/`, `records/`, `src/test/java/com/medicore/scheduling/`, `src/test/java/com/medicore/records/`, `db/migrations/V03x_clinical/`, `db/seeds/03_clinical/` | Module 2 Doctor Scheduling and Module 3 Health Records |
| D | Md. Fahad Rahman (240042123), @ifahad2k | `laboratory/`, `billing/`, `src/test/java/com/medicore/laboratory/`, `src/test/java/com/medicore/billing/`, `db/migrations/V04x_lab_billing/`, `db/seeds/04_lab_billing/` | Module 4 Laboratory and Module 5 Billing |

## Track A: shared setup and access

- Confirm the Java setup and JDK choice in Week 1.
- Set up shared config, DB connection/transaction helpers, exceptions, and terminal menu interface.
- Build login, BCrypt hashing, roles, permissions, and service-level permission checks.
- Build staff account management, basic admin reports (reading summaries from M1-M5), and routing for the limited patient terminal menu.
- Maintain `app/` startup wiring and shared files.
- Test valid/invalid login, inactive accounts, role changes, and denied permissions.

## Track B: patient, emergency, and beds

- Build patient registration, unique patient code, search, update, and optional `user_account_id` link for patient self-service.
- Build emergency intake with staff-assigned priority and waiting queue ordered by `(priority_level, arrival_time)`.
- Build bed availability display and transactional admit/discharge workflows for nurse/triage staff (one active admission per bed).
- Own `V02x_patient` migrations and `02_patient` fictional seeds.
- Test priority sorting and tie-breaking, bed occupancy rules, admission/discharge transactions, and invalid inputs.

## Track C: scheduling and records

- Build doctor profiles, schedules, and booking/rescheduling/cancelling appointments with overlap rejection.
- Support patient self-service booking and viewing only the logged-in patient's own appointments.
- Build visit records, basic history, and prescriptions linked to patients and optional appointments.
- Block non-doctors (such as Receptionists) from editing visit notes or prescriptions inside the service.
- Own `V03x_clinical` migrations and `03_clinical` fictional seeds.
- Test overlapping slots, reschedule/cancel freeing time, doctor-only edit enforcement, and patient own-record filtering.

## Track D: laboratory and billing

- Build lab test catalog (optional), doctor-requested lab orders, pending worklist, and result entry with confirmation (storing confirming user and timestamp, locking confirmed results from casual edits).
- Build invoices, invoice items from visits and lab tests, full/partial payments with `BigDecimal`, status updates (`UNPAID`, `PARTIALLY_PAID`, `PAID`), balance calculation, and plain-text receipts.
- Call M1 and M3 through service interfaces instead of touching their tables directly.
- Own `V04x_lab_billing` migrations and `04_lab_billing` fictional seeds.
- Test lab status transitions, confirmed result locking, invoice totals, partial payments, and negative/overpayment rejection.

## Review rotation

Request review from the next track in the cycle. If a PR changes folders owned by another track, also request that owning track.

| Author track | First review partner |
| --- | --- |
| A | B |
| B | C |
| C | D |
| D | A |

## Build order to avoid blockers

1. Agree on JDK version, build tool, service interfaces, and migration numbering in Week 1.
2. Track A shares common DB helpers and access interfaces; other tracks test against simple fakes while waiting.
3. Track B builds patient lookup, emergency queue, beds, and admissions.
4. Track C builds scheduling and visit records using Track B's patient interface.
5. Track D builds lab orders against Track C's visit interface and billing against patient/visit/lab lookup interfaces.
6. Track A wires all modules, admin reports, and the patient terminal menu in `app/`.
7. All tracks run shared integration tests under `src/test/java/com/medicore/integration/` covering Use Cases A, B, and C.
