# MediCore

MediCore is a terminal-based hospital management system for our 4-person SPL I course project (14 weeks, supervisor: Sabrina Islam). It is for classroom demo and uses fictional data only.

## Status

This repo currently holds the plan, architecture notes, collaboration templates, and starter folders. No Java code, SQL scripts, or Maven/Gradle build files have been added yet.

## Stack change from the proposal

The proposal PDF listed C#/.NET with Npgsql, Dapper, Spectre.Console, BCrypt, and xUnit, plus a terminal interface only. We plan to build it in Java instead (JDK version chosen in Week 1, Maven recommended, PostgreSQL JDBC, jBCrypt, JUnit 5, draw.io), and add a Java desktop GUI (JavaFX recommended, or Swing) for the mid-project demo while keeping room for terminal menus. Confirm both changes with Sabrina Islam before implementation starts.

## Planned modules

- Patient registration, staff-assigned emergency priority queue, beds, and admissions
- Doctor schedules and appointments
- Visit records and prescriptions
- Laboratory test orders and confirmed results
- Invoices, payments, balances, and receipts
- Login, staff roles, permissions, basic admin reports, and limited patient terminal menu

Staff enter emergency priority levels manually. The software does not diagnose patients or decide medical urgency automatically.

## Docs

- `docs/PROJECT_PLAN.md` covers scope, stakeholders, Java stack choices, 14-week timeline, and risks.
- `docs/ARCHITECTURE.md` covers module layout, the 15 classes, service interfaces, Use Cases A/B/C, and role permissions.
- `docs/DATABASE_DESIGN.md` covers planned PostgreSQL tables, constraints, and migration order.
- `docs/WORK_DISTRIBUTION.md` covers track ownership, review rotation, and build order.
- `docs/ROADMAP.md` splits the project in half and plans the first 50% for this week (Jan 3-9, 2027), including GUI work and the demo.
- `docs/GIT_WORKFLOW.md` covers branches, commits, pull requests, and the project board.
- `CONTRIBUTING.md` covers day-to-day team rules.

## Setup

Full build and run steps will be added once the team picks the JDK version and build tool in Week 1. Copy `.env.example` to `.env` locally for database settings and keep `.env` out of Git.
