# MediCore

MediCore is a terminal-based hospital management system for a 4-person university team project in SPL I. The project is planned for 14 weeks under supervisor Sabrina Islam. It is for a classroom demonstration and must use fictional data only.

## Project status

This repository contains the project plan, architecture notes, collaboration templates, and starter folder structure. No Java implementation, SQL scripts, or Maven/Gradle build files have been added yet.

## Important stack confirmation

The proposal PDF listed C#/.NET with Npgsql, Dapper, Spectre.Console, BCrypt, and xUnit. This repository is planned for Java with a JDK version to be picked in Week 1, Maven recommended, PostgreSQL JDBC, JLine 3 or Lanterna or Scanner, jBCrypt, JUnit 5, and draw.io. The team still needs to confirm this change with Sabrina Islam before implementation.

## Planned modules

- Patient, emergency cases, beds, and admissions
- Doctor scheduling and appointments
- Visit records and prescriptions
- Laboratory orders and results
- Billing, invoices, and payments
- User accounts, roles, and access checks

## Safety and scope

Use fictional patient and account data for development, tests, seed examples, screenshots, and classroom demonstrations. Do not enter real credentials or real patient information. This project does not make diagnoses or automatic medical urgency decisions.

## Repository guide

- `docs/PROJECT_PLAN.md` describes scope, stakeholders, the stack, schedule, and risks.
- `docs/ARCHITECTURE.md` describes planned modules, service boundaries, and use cases.
- `docs/DATABASE_DESIGN.md` describes planned tables and migration ranges.
- `docs/WORK_DISTRIBUTION.md` lists the track ownership and build order.
- `docs/GIT_WORKFLOW.md` describes branches, reviews, and the project board.
- `CONTRIBUTING.md` explains day-to-day contribution rules.

## Setup

Implementation setup instructions will be added after the team confirms the Java stack and picks a JDK version in Week 1. Copy `.env.example` to a local `.env` file when database configuration is introduced. Keep local secrets out of Git.
