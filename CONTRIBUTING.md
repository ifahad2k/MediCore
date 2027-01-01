# Contributing

This is a four-person SPL I project. Coordinate changes in your assigned track folders and use a pull request for shared work.

## Before coding

The proposal PDF listed C#/.NET with Npgsql, Dapper, Spectre.Console, BCrypt, and xUnit. This repository plans to use Java: choose the JDK version in Week 1, Maven is recommended, and the planned libraries are PostgreSQL JDBC, JLine 3 or Lanterna or Scanner, jBCrypt, JUnit 5, and draw.io. Confirm this change with Sabrina Islam before implementation.

Do not add Java code, SQL scripts, or Maven/Gradle build files until the project setup is agreed by the team and supervisor.

## Ownership

Check `.github/CODEOWNERS` and `docs/WORK_DISTRIBUTION.md` before changing files. Ask the relevant track owner before editing that track's implementation or database area. All tracks share `docs/` and `src/test/java/com/medicore/integration/`. Track A coordinates `.github/` and root files.

## Branches and pull requests

Use the branch naming and commit format in `docs/GIT_WORKFLOW.md`. Open pull requests against `develop`, use the pull request template, and request reviews from the assigned review partner. Keep each pull request focused and explain any migration ordering.

## Data and security

Use fictional names and data only. Do not commit credentials, local environment files, database dumps, or real patient information. Database access must use parameterized SQL. Passwords must be stored as BCrypt hashes. Services must enforce permissions; a hidden terminal menu option is not an access check.

## Tests and docs

Add focused tests for behavior you change. Update the related documentation or diagrams when the design, workflow, or user-facing behavior changes. List the tests run in the pull request.
