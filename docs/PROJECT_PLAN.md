# Project plan

## Summary

MediCore is a terminal-based hospital management system for our four-person SPL I project (14 weeks, supervisor: Sabrina Islam), stored in PostgreSQL and demonstrated using fictional data only.

The proposal PDF listed C#/.NET (`Npgsql`, `Dapper`, `Spectre.Console`, `BCrypt`, `xUnit`). We plan to use Java instead; confirm this change with Sabrina Islam before implementation starts.

## Scope

Version 1 covers the six core modules: patient registration, emergency cases and beds/admissions, doctor scheduling and appointments, visit records and prescriptions, laboratory orders and results, billing/payments/receipts, and access/administration (staff roles, basic admin reports, and a limited patient terminal menu). Everything runs in the terminal backed by PostgreSQL, with fictional demo data and unit plus integration tests.

## Out of scope

- AI diagnosis
- Automatic medical urgency or treatment decisions
- Real online payments
- Insurance claims
- Ambulance tracking
- Public web portal

## Stakeholders

| Stakeholder | Main need |
| --- | --- |
| Receptionist | Register and find patients; book, change, and cancel appointments |
| Doctor | View past visit details; add notes, prescriptions, and lab requests |
| Nurse / triage staff | Record staff-assigned emergency priority; check bed availability; record admissions and discharges |
| Lab technician | View pending test requests; enter and confirm results |
| Cashier | Prepare bills from services and tests; record payments; print receipts |
| Admin | Manage staff accounts, roles, permissions, and basic reports |
| Patient | Book a visit and view own appointments and profile from a limited terminal menu |

## Planned Java stack

| Area | Planned choice |
| --- | --- |
| Language and runtime | Java; agree on one JDK version in Week 1 |
| Build | Maven recommended (add wrapper in Week 1) |
| Database | PostgreSQL |
| Database access | PostgreSQL JDBC with parameterized statements |
| User interface | Pick JavaFX (recommended) or Swing desktop GUI in Week 1; keep terminal option if needed (confirm with supervisor) |
| Password hashing | jBCrypt |
| Tests | JUnit 5 |
| Diagrams | draw.io |

## Fourteen-week timeline

This follows Proposal Section 12, with Tracks A-D (see `WORK_DISTRIBUTION.md`) working in parallel once shared interfaces and tables are agreed. For the 7-day plan to finish the first 50% (Jan 3-9, 2027) and the teacher demo, see `ROADMAP.md`.

| Weeks | Proposal milestone | Track A: Access and shared setup | Track B: Patient and beds | Track C: Scheduling and records | Track D: Lab and billing |
| --- | --- | --- | --- | --- | --- |
| 1-2 | Agree requirements, classes, tables, repo, DB, and login (M6 starts) | Repo/build setup, DB config, shared interfaces, login and BCrypt, V01x tables | ER diagram, patient/emergency/bed/admission design, V02x tables | Doctor/appointment/visit/prescription design, V03x tables | Lab/invoice/payment design, V04x tables |
| 3-4 | Patient registration, doctor schedules, booking and conflict checks (M1, M2) | Permission checks, session context, terminal menu router | Patient registration, unique patient code, search/update, tests | Doctor schedules, book/change/cancel appointments, overlap checks | Lab test catalog, order creation interface for Track C, tests |
| 5-6 | Emergency queue, beds, admission, doctor notes, and prescriptions (M1, M3) | Staff account CLI, limited patient menu shell, M1 milestone check | Priority and arrival-time queue, bed list, admit/discharge transactions | Visit records, basic history, prescriptions, doctor-only edit check | Pending worklist, result entry and confirmation |
| 7-8 | Lab requests, worklist, results, and links to visit records (M4) | Basic admin reports using read-only summaries | Patient profile lookup for the patient menu, fictional seeds | Connect doctor lab request menu to lab service | Finish lab link to visit records; start invoice model |
| 9-10 | Invoices, payments, receipts; finish roles and basic reports (M5, M6) | Finish role/permission management and basic admin reports | Edge-case fixes (occupied bed discharge, duplicate patient warning) | Edge-case fixes (reschedule/cancel, history display) | Finish invoices, partial/full payments, balances, and receipts |
| 11-12 | Connect all 6 modules; test full journeys and invalid inputs | Use Case C tests, permission checks, CI checks | Use Case B tests, priority tie-breaking tests | Use Case A clinical tests | Use Case A lab and billing tests, payment limit tests |
| 13-14 | Fix remaining bugs, sample data, docs, report, and presentation | Final integration, README/report assembly, demo script | Final patient/emergency seeds and demo walkthrough | Final clinical seeds and demo walkthrough | Final lab/billing seeds and demo walkthrough |

## Main risks

| Risk | Response |
| --- | --- |
| Supervisor has not approved C#/.NET to Java switch | Confirm with Sabrina Islam in Week 1 and update proposal Sections 5, 11, and 14 if required |
| Different JDK or PostgreSQL versions across laptops | Pick one JDK and PostgreSQL major version in Week 1 and document them |
| Late schema or interface changes block other tracks | Freeze V01x-V04x tables and service interfaces early; review edits across tracks together |
| Appointment, admission, or payment edge cases missed | Pair service checks with PostgreSQL constraints and unit tests |
| Slow start in shared setup delays Tracks B-D | Track A shares interfaces early so other tracks can test against simple fakes |
| Too much time spent on UI styling | Keep screens plain first; adjust styling only after core modules work |
