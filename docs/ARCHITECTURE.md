# Architecture

## Module structure

Each feature module has four folders: `model` holds data classes and enums, `repository` runs PostgreSQL queries, `service` owns rules and permission checks, and `cli` handles terminal menus. Menus call services. Services call their own repository and call other modules through agreed service interfaces without querying or changing another module's tables directly.

```mermaid
flowchart TD
    App[app: startup and menu routing] --> CLI[Module CLI]
    CLI --> Service[Module service]
    Service --> Repo[Module repository]
    Repo --> DB[(PostgreSQL)]
    Service --> Shared[common: config, db, exceptions, UI, utilities]
    Service --> Other[Other module service interface]
```

```mermaid
flowchart LR
    App --> Access
    App --> Patient
    App --> Scheduling
    App --> Records
    App --> Laboratory
    App --> Billing
    Access --> Common
    Patient --> Common
    Scheduling --> Common
    Records --> Common
    Laboratory --> Common
    Billing --> Common
    Scheduling --> Patient
    Records --> Patient
    Records --> Scheduling
    Laboratory --> Records
    Billing --> Patient
    Billing --> Laboratory
```

## Planned classes (from Proposal Section 9)

| Class | Module | Purpose |
| --- | --- | --- |
| Patient | patient | Patient ID and basic fictional details, with optional login link |
| EmergencyCase | patient | Staff-assigned priority level, arrival time, and waiting status |
| Bed | patient | Bed label, ward, and availability status |
| Admission | patient | Active or discharged stay linking a patient to a bed |
| Doctor | scheduling | Doctor identity, specialty, and consultation fee |
| Appointment | scheduling | Patient, doctor, start/end time, and booking status |
| VisitRecord | records | Visit notes and basic history linked to patient, doctor, and optional appointment |
| Prescription | records | Medicine instructions linked to a visit record |
| LabOrder | laboratory | Requested test linked to visit record and patient, with status |
| LabResult | laboratory | Entered and confirmed result linked to a lab order |
| Invoice | billing | Total, paid amount, balance, and status for recorded services |
| InvoiceItem | billing | Individual charge from a visit or lab test |
| Payment | billing | Recorded payment amount and receipt reference |
| UserAccount | access | Login username, BCrypt hash, active flag, and role |
| Role | access | Named role and set of permissions |

## Shared service interfaces

Confirm exact method signatures in Week 1 so every track can unit-test with simple fakes before other modules are ready.

- `AccessControlService` (`access`): logged-in session and permission check called inside services.
- `PatientLookupService` (`patient`): verify patient exists, look up summary, map a patient login to `patient_id`.
- `AppointmentLookupService` (`scheduling`): doctor/appointment checks and consultation fee lookup.
- `VisitRecordService` (`records`): validate visit ID for lab requests and billing.
- `LabOrderLookupService` (`laboratory`): create lab orders from doctor visits and return billable tests.
- Summary read methods from M1-M5 (`BedAdmissionSummaryService`, `BillingSummaryService`, etc.) for basic admin reports in M6.

Multi-table updates inside one module (such as admitting a patient and marking a bed occupied, or recording a payment and updating the invoice balance) must run in a single database transaction.

## Use cases (from Proposal Section 8)

### A. Regular appointment

```mermaid
sequenceDiagram
    actor Rec as Receptionist
    actor Doc as Doctor
    actor Lab as Lab Technician
    actor Cash as Cashier
    participant M1 as patient
    participant M2 as scheduling
    participant M3 as records
    participant M4 as laboratory
    participant M5 as billing

    Rec->>M1: Register or find patient
    Rec->>M2: Book appointment (reject overlap)
    Doc->>M3: Open history, write visit notes & prescription
    Doc->>M4: Request lab test (if needed)
    Lab->>M4: View pending tests, enter & confirm result
    Cash->>M5: Create invoice from visit/lab services
    Cash->>M5: Record payment & print receipt
```

### B. Emergency admission

Staff, not software, decide medical urgency and treatment. Nurses assign the priority level; the application only orders waiting cases by priority and then arrival time.

```mermaid
flowchart LR
    Arrive[Emergency case] --> Reg[Register or find patient]
    Reg --> Priority[Nurse assigns priority level]
    Priority --> Queue[Order waiting queue by priority, then arrival time]
    Queue --> Bed{Available bed?}
    Bed -->|Yes| Admit[Assign bed and record admission in one transaction]
    Bed -->|No| Wait[Keep WAITING status]
    Wait --> Bed
    Admit --> Discharge[Discharge patient and free bed in one transaction]
```

### C. Access control and patient booking

```mermaid
flowchart TD
    Login[Terminal login with BCrypt] --> Check{Valid active account?}
    Check -->|No| Reject[Reject login]
    Check -->|Yes| Route[Load role-allowed menu]
    Route --> Admin[Admin: staff accounts, roles, basic reports]
    Route --> Staff[Staff: menus for their role]
    Route --> Patient[Patient: own profile, book visit, own appointments]
    Staff --> Guard[Service checks permission before every action]
    Patient --> Own[Service checks target patient matches logged-in account]
```

## Role permissions

Permissions are checked in services. Hiding a menu item only cleans up the screen.

| Role | Allowed actions |
| --- | --- |
| Receptionist | Register and search patients; book, change, and cancel appointments. Cannot edit doctor notes or assign emergency priority |
| Nurse / triage staff | Record staff-assigned emergency priority; check bed availability; admit and discharge patients |
| Doctor | View schedule and patient history; write visit notes, prescriptions, and lab requests; view lab results |
| Lab technician | View pending lab orders; enter and confirm lab results |
| Cashier | Create invoices from visits and lab tests; record payments; print receipts |
| Admin | Manage staff accounts, roles, and permissions; view basic reports (no automatic edit access to medical notes) |
| Patient | Limited terminal menu to log in, book a visit, and view own appointments and profile (no public web portal) |

## Data and security rules

- Hash passwords with BCrypt via jBCrypt; never store or log plain passwords.
- Use JDBC `PreparedStatement` parameters for all SQL values.
- Use `BigDecimal` for money (PostgreSQL `NUMERIC(12, 2)`), never `double` or `float`.
- Use PostgreSQL `TIMESTAMP WITH TIME ZONE` for event times.
- Check permissions and validate inputs inside services, returning readable errors at the terminal menu.
