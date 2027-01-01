# Database design

This is a schema plan, not runnable SQL. No `.sql` files are included yet. All seeds must use fictional data.

## Migration ownership and order

Use forward-only migrations with increasing version numbers. Do not edit a migration after teammates apply it; add a new migration instead.

| Range | Owner | Area |
| --- | --- | --- |
| V010-V019 | Track A | Roles, permissions, and user accounts |
| V020-V029 | Track B | Patients, beds, emergency cases, and admissions |
| V030-V039 | Track C | Doctors, schedules, appointments, visit records, and prescriptions |
| V040-V049 | Track D | Lab catalog/orders/results, invoices, invoice items, and payments |

Coordinate any cross-area foreign key with the owner of the referenced table.

## Entity relationships

```mermaid
erDiagram
    ROLE ||--o{ USER_ACCOUNT : assigned
    USER_ACCOUNT ||--o| PATIENT : optional_login
    USER_ACCOUNT ||--o| DOCTOR : optional_login
    PATIENT ||--o{ EMERGENCY_CASE : has
    PATIENT ||--o{ ADMISSION : has
    BED ||--o{ ADMISSION : assigned_to
    EMERGENCY_CASE ||--o| ADMISSION : may_lead_to
    DOCTOR ||--o{ DOCTOR_SCHEDULE : defines
    DOCTOR ||--o{ APPOINTMENT : attends
    PATIENT ||--o{ APPOINTMENT : books
    APPOINTMENT ||--o| VISIT_RECORD : may_create
    PATIENT ||--o{ VISIT_RECORD : has
    DOCTOR ||--o{ VISIT_RECORD : writes
    VISIT_RECORD ||--o{ PRESCRIPTION : includes
    VISIT_RECORD ||--o{ LAB_ORDER : requests
    LAB_TEST_CATALOG ||--o{ LAB_ORDER : specifies
    LAB_ORDER ||--o| LAB_RESULT : produces
    PATIENT ||--o{ INVOICE : billed
    INVOICE ||--|{ INVOICE_ITEM : contains
    INVOICE ||--o{ PAYMENT : receives
```

## Planned tables and constraints

| Table | Key fields and constraints |
| --- | --- |
| `role` | Primary key; unique role name; linked permissions table agreed with Track A |
| `user_account` | Primary key; unique username; BCrypt `password_hash`; `role_id` FK; `is_active` flag |
| `patient` | Primary key; unique `patient_code`; required name and registration time; optional contact fields; optional unique `user_account_id` FK for patient login |
| `bed` | Primary key; unique bed code; ward; `status` check (`AVAILABLE`, `OCCUPIED`, `MAINTENANCE`) |
| `emergency_case` | Primary key; `patient_id` FK; staff-assigned `priority_level` (check constraint, e.g. 1=critical to 4=non-urgent); `arrival_time`; `status` (`WAITING`, `ADMITTED`, `DISCHARGED`, `CANCELLED`); `recorded_by` FK to `user_account`; index on `(status, priority_level, arrival_time)` |
| `admission` | Primary key; `patient_id` FK; `bed_id` FK; optional `emergency_case_id` FK; `admitted_at`; optional `discharged_at` (after `admitted_at`); `status` (`ACTIVE`, `DISCHARGED`); `admitted_by` FK; partial unique index allowing at most one `ACTIVE` admission per bed |
| `doctor` | Primary key; unique `doctor_code`; name; specialty; `consultation_fee` (`NUMERIC(12,2) >= 0`); optional `user_account_id` FK; `is_active` flag |
| `doctor_schedule` | Primary key; `doctor_id` FK; `day_of_week`; `start_time`; `end_time` (`end_time > start_time`); `is_active` flag |
| `appointment` | Primary key; `patient_id` FK; `doctor_id` FK; `start_at`; `end_at` (`end_at > start_at`); `status` (`BOOKED`, `COMPLETED`, `CANCELLED`, `RESCHEDULED`); `created_by` FK; block overlapping `BOOKED` slots per doctor (service check plus optional PostgreSQL `EXCLUDE USING gist` with `btree_gist`) |
| `visit_record` | Primary key; `patient_id` FK; `doctor_id` FK; optional unique `appointment_id` FK; `visit_at`; notes; edits restricted to Doctor role in service |
| `prescription` | Primary key; `visit_record_id` FK; medicine name, dosage, frequency, `duration_days > 0`, instructions |
| `lab_test_catalog` | Optional reference table: primary key; unique `test_code`; test name; `standard_fee` (`NUMERIC(12,2) >= 0`); `is_active` |
| `lab_order` | Primary key; `patient_id` FK; `visit_record_id` FK; `requested_by_doctor_id` FK; optional `test_catalog_id` FK or test name; `status` (`PENDING`, `COMPLETED`, `CANCELLED`); `requested_at` |
| `lab_result` | Primary key; unique `lab_order_id` FK; result value/text; `confirmed_by` FK to `user_account`; `confirmed_at` |
| `invoice` | Primary key; unique `invoice_number`; `patient_id` FK; `total_amount` and `paid_amount` as `NUMERIC(12,2)` with `paid_amount >= 0` and `paid_amount <= total_amount`; `status` (`UNPAID`, `PARTIALLY_PAID`, `PAID`, `VOID`) |
| `invoice_item` | Primary key; `invoice_id` FK; description; `quantity > 0`; `unit_price >= 0`; optional `visit_record_id` / `lab_order_id` links to prevent billing the same item twice |
| `payment` | Primary key; `invoice_id` FK; `amount > 0`; `paid_at`; offline demo method (`CASH`, `CARD_MANUAL`, etc.); unique `receipt_number`; `received_by` FK |

Keep money in `NUMERIC(12, 2)` mapped to Java `BigDecimal`, and event times in `TIMESTAMP WITH TIME ZONE`. Update `invoice.paid_amount` and `invoice.status` in the same transaction as inserting a payment.

## Seed data

Store fictional seed scripts inside each track's `db/seeds/` folder:

- `01_access/`: roles, permissions, and 1 fictional demo account per role (BCrypt hashes).
- `02_patient/`: sample patients, ER and ward beds, waiting emergency cases including a priority tie to test arrival-time ordering, and 1 active admission.
- `03_clinical/`: sample doctors with schedules, appointments, visit records, and prescriptions.
- `04_lab_billing/`: sample lab tests, pending and completed orders, and unpaid/partial/paid invoices.
