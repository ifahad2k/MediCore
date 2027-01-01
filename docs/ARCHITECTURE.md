# Architecture

## Module structure

Each feature module is planned to have four parts. `model` contains domain objects, `repository` handles PostgreSQL reads and writes, `service` owns rules and permissions, and `cli` presents terminal workflows. The CLI calls services. Services call their own repositories and other modules through agreed service interfaces. A module must not query or change another module's tables directly.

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

## Planned domain classes

The first design includes these 15 classes. Track owners should agree on fields and service boundaries before implementation.

| Class | Module | Purpose |
| --- | --- | --- |
| Patient | patient | Demographic details for a fictional demo patient |
| EmergencyCase | patient | Emergency intake details and workflow status |
| Bed | patient | Bed identity and availability |
| Admission | patient | Patient stay and bed assignment |
| Doctor | scheduling | Doctor identity and specialty |
| Appointment | scheduling | Scheduled patient/doctor visit |
| VisitRecord | records | Notes and outcome of a doctor visit |
| Prescription | records | Medication instructions recorded during a visit |
| LabOrder | laboratory | Requested test linked to a patient or visit |
| LabResult | laboratory | Result entered for a lab order |
| Invoice | billing | Amount due for a patient service |
| InvoiceItem | billing | Individual charge on an invoice |
| Payment | billing | Demo payment entry against an invoice |
| UserAccount | access | Login identity and stored password hash |
| Role | access | Named set of system permissions |

## Shared service interfaces

Modules should expose narrow service interfaces for cross-module work. Planned examples include `PatientLookupService` for patient identity and registration checks, `AppointmentLookupService` for visit linkage, `VisitRecordService` for lab order context, `LabOrderLookupService` for billing references, and `AccessControlService` for account and permission checks. These are design names, not implementation files. Teams should confirm the exact methods before coding.

## Use cases

### A. Reception and admission

```mermaid
flowchart LR
    Receptionist --> Register[Register patient]
    Receptionist --> Emergency[Record emergency intake]
    Receptionist --> Bed[Check available bed]
    Receptionist --> Admission[Create or close admission]
    Register --> PatientModule[Patient service]
    Emergency --> PatientModule
    Bed --> PatientModule
    Admission --> PatientModule
    PatientModule --> Database[(PostgreSQL)]
```

### B. Doctor visit

```mermaid
flowchart LR
    Doctor --> Schedule[Review schedule]
    Doctor --> Appointment[Open appointment]
    Doctor --> Visit[Record visit]
    Doctor --> Prescription[Add prescription]
    Schedule --> SchedulingService[Scheduling service]
    Appointment --> SchedulingService
    Visit --> RecordsService[Records service]
    Prescription --> RecordsService
    RecordsService --> PatientLookup[Patient service interface]
    RecordsService --> Database[(PostgreSQL)]
```

### C. Lab and cashier

```mermaid
flowchart LR
    Doctor --> Order[Request lab test]
    Technician[Lab technician] --> Result[Enter lab result]
    Cashier --> Invoice[Review invoice]
    Cashier --> Payment[Record demo payment]
    Order --> LabService[Laboratory service]
    Result --> LabService
    LabService --> RecordsService[Records service interface]
    Invoice --> BillingService[Billing service]
    Payment --> BillingService
    BillingService --> LabLookup[Lab service interface]
    BillingService --> Database[(PostgreSQL)]
```

## Role permissions

Permission checks belong in services so they apply even when a caller is not the normal terminal menu.

| Role | Planned permissions |
| --- | --- |
| Receptionist | Register and find patients; create appointments; manage admissions and bed assignments |
| Doctor | View assigned schedule; view relevant patient records; record visits, prescriptions, and lab orders |
| Nurse / triage | Record emergency intake details and view bed/admission status |
| Lab technician | View lab work queue and enter or update lab results |
| Cashier | View billable items, issue invoices, and record demo payments |
| Admin | Manage user accounts, roles, and application setup; no automatic access to all clinical details unless explicitly approved |
| Patient | No login or public portal is planned; represented in staff workflows only |

## Data and security rules

- Hash passwords with BCrypt through jBCrypt; never store or log plain passwords.
- Use JDBC `PreparedStatement` parameters for values in SQL.
- Represent money with `BigDecimal`, not floating-point types.
- Store event times with PostgreSQL `TIMESTAMP WITH TIME ZONE` and use a consistent application time-zone policy.
- Enforce permissions inside services and validate data at service boundaries.
- Use fictional data only in the repository and demo.
