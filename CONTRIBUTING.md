# Contributing

This is a four-person SPL I project. Work inside your assigned track folders and use pull requests for changes to `develop`.

## Before coding

Confirm the Java stack change and Week 1 setup choices (JDK version, build tool, terminal library) described in `README.md` before adding Java code, SQL scripts, or build files.

## Ownership

Check `.github/CODEOWNERS` and `docs/WORK_DISTRIBUTION.md` before changing files. Ask the owning track before editing another module's code or migration range. All tracks share `docs/` and `src/test/java/com/medicore/integration/`. Track A coordinates `.github/` and root files.

## Branches and pull requests

Follow the branch naming and commit format in `docs/GIT_WORKFLOW.md`. Open pull requests against `develop`, fill out the PR template, and request review from the next track in the rotation (plus the owning track if you edited another track's folder). Keep each PR focused on one task and note any migration ordering.

## Data and security

Use fictional names and contact values everywhere. Never commit `.env`, passwords, database dumps, or real patient details. Use parameterized SQL and BCrypt password hashes. Check permissions inside service classes rather than relying only on hidden terminal menus.

## Tests and docs

Add tests for the behavior and bad inputs you handle. Update related docs or draw.io diagrams when tables, service interfaces, or workflows change, and list the tests you ran in the PR.
