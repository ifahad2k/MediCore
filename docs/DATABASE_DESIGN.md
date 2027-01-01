# Database design

This document describes a plan, not executable SQL. No SQL scripts are included yet. All seed examples must use fictional data.

## Migration ownership and order

Use forward-only migrations with unique, increasing version numbers. Do not edit a migration after it has been applied by a teammate; add a new migration to correct it.

| Range | Owner | Area |
| --- | --- | --- |
| V010-V019 | Track A | Shared setup, accounts, and roles |
| V020-V029 | Track B | Patients, emergency cases, beds, and admissions |
| V030-V039 | Track C | Doctors, appointments, visit records, and prescriptions |
| V040-V049 | Track D | Lab orders/results, invoices, invoice items, and payments |

Apply migrations by numeric version. A later track should coordinate any cross-area foreign key with the owner of the referenced table. Keep each migration small and safe to apply in order.

## Planned entity relationships

```mermaid
erDiagram
    PATIENT ||--o{ EMERGENCY_CASE : has
    PATIENT ||--o{ ADMISSION : has
    BED ||--o{ ADMISSION : assigned_to
    DOCTOR ||--o{ APPOINTMENT : attends
    PATIENT ||--o{ APPOINTMENT : books
    APPOINTMENT ||--o| VISIT_RECORD : may_create
    PATIENT ||--o{ VISIT_RECORD : has
    VISIT_RECORD ||--o{ PRESCRIPTION : includes
    VISIT_RECORD ||--o{ LAB_ORDER : requests
    LAB_ORDER ||--o| LAB_RESULT : produces
    PATIENT ||--o{ INVOICE : billed
    INVOICE ||--|{ INVOICE_ITEM : contains
    INVOICE ||--o{ PAYMENT : receives
    ROLE ||--o{ USER_ACCOUNT : assigned
```

## Planned tables and constraints

| Table | Planned fields and constraints |
| --- | --- |
| `patient` | Primary key; fictional demo identifiers; required names and registration time; optional contact fields |
| `emergency_case` | Primary key; patient foreign key; intake time and status; notes must not contain real patient details |
| `bed` | Primary key; unique bed label; status constrained to known values |
| `admission` | Primary key; patient and bed foreign keys; admission and optional discharge times; discharge must be after admission; at most one active admission per bed using a partial unique constraint |
| `doctor` | Primary key; required display name and specialty; active flag |
| `appointment` | Primary key; patient and doctor foreign keys; start and end times with end after start; prevent overlapping appointments for a doctor, preferably with a PostgreSQL exclusion constraint over a time range and `btree_gist` |
| `visit_record` | Primary key; patient foreign key; optional appointment reference; visit time and clinical note fields limited to fictional demo use |
| `prescription` | Primary key; visit record foreign key; medicine and instruction text; no real medication advice for use outside the demo |
| `lab_order` | Primary key; patient and optional visit references; test name and status |
| `lab_result` | Primary key; unique lab order reference; result text and entered time |
| `invoice` | Primary key; patient foreign key; total and paid amounts as exact decimal values; `paid_amount >= 0` and `paid_amount <= total_amount` |
| `invoice_item` | Primary key; invoice foreign key; description, quantity, unit amount; nonnegative quantity and amount |
| `payment` | Primary key; invoice foreign key; positive amount; payment time and demo payment method; total recorded payments must not exceed invoice total |
| `role` | Primary key; unique role name; permission definitions agreed with Track A |
| `user_account` | Primary key; unique username; BCrypt password hash only; role foreign key; active flag |

Use foreign keys for relationships, `NOT NULL` for required values, `CHECK` constraints for basic ranges, and unique constraints where identified. Keep money in `NUMERIC`/`DECIMAL` columns mapped to Java `BigDecimal`. Use `TIMESTAMP WITH TIME ZONE` for event times. Define how invoice totals and payment totals are kept consistent before writing migrations.

## Fictional seed data

- Add a small, clearly fictional set of accounts and role assignments.
- Use made-up patient names and clearly non-real contact values.
- Include a few doctors, beds, appointments, visits, lab workflows, invoices, and payments for demo paths.
- Do not use copied hospital records, real phone numbers, real addresses, or real credentials.
- Keep seed files in the track-owned `db/seeds/` folders and document any reset assumptions.
