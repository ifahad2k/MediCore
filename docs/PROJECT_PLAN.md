# Project plan

## Project summary

MediCore is a terminal-based hospital management system for a four-person university team project in SPL I. The planned work period is 14 weeks. The supervisor is Sabrina Islam. The system is for a classroom demonstration using fictional data only.

## Proposal stack change

The proposal PDF listed C#/.NET with Npgsql, Dapper, Spectre.Console, BCrypt, and xUnit. This repository plans to use Java instead: pick the JDK version in Week 1, Maven is recommended, PostgreSQL JDBC for database access, JLine 3 or Lanterna or Scanner for the terminal interface, jBCrypt for password hashing, JUnit 5 for tests, and draw.io for diagrams. The team still needs to confirm this change with Sabrina Islam before implementation.

## Scope

The planned system supports patient registration, emergency case intake, bed and admission tracking, doctor schedules and appointments, visit records and prescriptions, lab orders and results, invoices and payments, and role-based accounts. Staff use a terminal menu. The system stores information in PostgreSQL and supports a classroom demonstration with fictional data.

## Out of scope

- AI diagnosis
- Automatic medical urgency decisions
- Real online payments
- Insurance processing
- Ambulance tracking
- Public web portal
- Use with real patient or credential data

## Stakeholders

| Stakeholder | Planned use |
| --- | --- |
| Receptionist | Register patients, manage appointments, and check admissions |
| Doctor | Review appointments and record visits and prescriptions |
| Nurse / triage | Record intake details and help staff manage emergency cases |
| Lab technician | Process lab orders and enter results |
| Cashier | Prepare invoices and record demo payments |
| Admin | Manage accounts, roles, and basic system setup |
| Patient | Represented in the system as a person with registration and care records; no public portal is planned |

## Planned Java stack

| Area | Planned choice |
| --- | --- |
| Language and runtime | Java; choose JDK version in Week 1 |
| Build | Maven recommended; no build file until the team confirms setup |
| Database | PostgreSQL |
| Database access | PostgreSQL JDBC with parameterized statements |
| Terminal interface | Compare JLine 3, Lanterna, or plain Scanner in Week 1 |
| Password hashing | jBCrypt |
| Tests | JUnit 5 |
| Diagrams | draw.io |

## Fourteen-week timeline

Tracks A-D are described in `WORK_DISTRIBUTION.md`. Tracks work in parallel after shared interfaces and database setup are agreed.

| Week | Track A: Access and shared setup | Track B: Patient and beds | Track C: Scheduling and records | Track D: Laboratory and billing | Checkpoint |
| --- | --- | --- | --- | --- | --- |
| 1 | Agree Java setup, JDK choice, repository rules, and service contracts | Review patient and admission needs | Review schedule and record needs | Review lab and billing needs | Confirm proposal stack change with Sabrina Islam |
| 2 | Define shared configuration, account, and role design | Define patient, emergency, bed, and admission design | Define doctor, appointment, visit, and prescription design | Define lab and invoice design | Requirements and design review |
| 3 | Prepare common setup and access migration plan | Prepare patient migration and fictional seed plan | Prepare clinical migration plan | Prepare lab/billing migration plan | Review schema ownership |
| 4 | Build shared service and permission boundaries | Implement patient registration and search | Implement doctor and appointment service design | Implement lab order and invoice service design | Unit-test plans reviewed |
| 5 | Implement account and role service | Implement emergency cases and bed status | Implement visit records and prescriptions | Implement lab results and payment behavior | Cross-track API review |
| 6 | Integrate authentication with terminal flow | Test patient and admission cases | Test scheduling and record cases | Test lab and billing cases | Module checkpoint and integration demo |
| 7 | Review authorization and shared error handling | Connect patient flows to shared services | Connect appointments to patient services | Connect lab orders to records services | Integration checkpoint |
| 8 | Support integration fixes | Validate admission transitions | Validate appointment and record flows | Validate lab and billing workflows | End-to-end test pass |
| 9 | Review access edge cases | Improve patient and bed validation | Improve schedule conflict handling | Improve invoice/payment validation | Stabilization review |
| 10 | Help run regression tests | Verify patient scenarios | Verify clinical scenarios | Verify lab and billing scenarios | Feature-complete checkpoint |
| 11 | Fix defects and review permissions | Fix defects and update docs | Fix defects and update docs | Fix defects and update docs | Demo script draft |
| 12 | Review security and demo configuration | Test fictional patient scenarios | Test appointment and visit scenarios | Test lab and cashier scenarios | Demo readiness checkpoint |
| 13 | Support final integration and rehearsal | Rehearse reception/admission flow | Rehearse doctor flow | Rehearse lab/cashier flow | Final review and fixes |
| 14 | Tag release candidate and present setup | Present patient and bed work | Present scheduling and records | Present laboratory and billing | Final classroom demonstration |

## Main risks

| Risk | Response |
| --- | --- |
| Supervisor has not approved the change from the proposal's C# stack to Java | Ask Sabrina Islam for confirmation before implementation and record the decision |
| Shared schema or interfaces change late | Agree contracts early, use migration ownership ranges, and review cross-track changes |
| Tracks build against unfinished modules | Use stubs or agreed service interfaces, then follow the build order in `WORK_DISTRIBUTION.md` |
| Appointment, admission, or payment edge cases are missed | Define database constraints and focused service tests before integration |
| Real-looking demo data is mistaken for real patient data | Use clearly fictional records and avoid copying real details |
| The project scope grows beyond 14 weeks | Keep the out-of-scope list visible and prioritize the classroom workflows |
| Team members make overlapping changes | Keep pull requests focused and follow folder ownership and review rotation |
