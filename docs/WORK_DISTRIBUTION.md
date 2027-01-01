# Work distribution

Four tracks own feature areas. All tracks share `docs/` and `src/test/java/com/medicore/integration/`. Track A coordinates `.github/` and root files. `.github/CODEOWNERS` lists the actual GitHub usernames.

| Track | Owner | Folders and module | Module |
| --- | --- | --- | --- |
| A | Md Sameer Abdullah (240042107), @M-mahfuj321 | `app/`, `common/`, `access/`, `src/test/java/com/medicore/access/`, `db/migrations/V01x_access/`, `db/seeds/01_access/` | Shared setup; Module 6 Access and Admin |
| B | Md Mustakim Mahfuj (240042155), @ifahad2k | `patient/`, `src/test/java/com/medicore/patient/`, `db/migrations/V02x_patient/`, `db/seeds/02_patient/` | Module 1 Patient, Emergency and Beds |
| C | Md. Rakibul Hasan Shuvo (240042108), @Sameer-Abdullah-1117 | `scheduling/`, `records/`, tests under `src/test/java/com/medicore/scheduling/` and `src/test/java/com/medicore/records/`, `db/migrations/V03x_clinical/`, `db/seeds/03_clinical/` | Module 2 Doctor Scheduling and Module 3 Health Records |
| D | Md. Fahad Rahman (240042123), @Rakib4266 | `laboratory/`, `billing/`, tests under `src/test/java/com/medicore/laboratory/` and `src/test/java/com/medicore/billing/`, `db/migrations/V04x_lab_billing/`, `db/seeds/04_lab_billing/` | Module 4 Laboratory and Module 5 Billing |

## Track A: shared setup and access

- Confirm the Java setup decision with the supervisor and choose the JDK version in Week 1.
- Agree common configuration, database connection, exception, and terminal UI patterns.
- Define account and role behavior and service-level permission checks.
- Maintain the application entry point and shared service contracts.
- Write focused tests for authentication, role assignment, and denied permissions.
- Keep root files, `.github/`, shared docs, and integration tests coordinated with the team.

## Track B: patient, emergency, and beds

- Design patient registration and search using fictional details.
- Implement emergency intake status and bed availability workflows.
- Track admission creation, bed assignment, discharge, and bed release.
- Define patient, emergency, bed, and admission migrations and fictional seeds.
- Test invalid inputs, patient lookup, bed occupancy, admission transitions, and one active admission per bed.

## Track C: scheduling and records

- Design doctor availability and appointment scheduling.
- Implement visit records and prescriptions through service boundaries.
- Coordinate patient identity lookups with Track B.
- Define clinical migrations and fictional seeds.
- Test overlapping appointments, schedule changes, visit linkage, and prescription validation.

## Track D: laboratory and billing

- Implement lab orders and lab result entry.
- Implement invoices, invoice items, and demo payments.
- Request visit and patient context through service interfaces instead of querying other modules' tables.
- Define lab/billing migrations and fictional seeds.
- Test lab order lifecycle, invoice totals, payment limits, and payment recording.

## Review rotation

Review the next track in the cycle. Every pull request should also get the relevant code owner review.

| Author track | First review partner |
| --- | --- |
| A | B |
| B | C |
| C | D |
| D | A |

## Build order to avoid blockers

1. Agree the stack, JDK version, common conventions, service interfaces, and migration numbering.
2. Track A defines common database and access contracts; other tracks can use agreed interface stubs.
3. Track B establishes patient identity, emergency, bed, and admission contracts.
4. Track C builds scheduling and records against Track B's patient interface.
5. Track D builds lab work against Track C's visit/records interface and billing against approved patient/lab lookup interfaces.
6. Track A connects startup and access controls to the completed service workflows.
7. All tracks integrate through service interfaces and run the shared integration tests.

Changes to another track's folders need agreement from that owner before the pull request is merged.
