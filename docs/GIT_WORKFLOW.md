# Git workflow

## Branches

- `main`: reviewed, demo-ready work at milestone checkpoints.
- `develop`: daily integration branch.
- Short-lived task branches from `develop`: `feat/<module>-<topic>`, `fix/<module>-<topic>`, `docs/<topic>`, `chore/<topic>`, `test/<module>-<topic>`.

Open pull requests back into `develop`. Squash-merge feature PRs into `develop`, and merge `develop` into `main` with a regular merge commit at milestone checkpoints.

## Commits

Format: `<type>(<scope>): <summary>`

Examples: `feat(patient): add priority queue sorting`, `test(billing): cover payment limit`, `docs(plan): update week 6 checkpoint`.

## Pull requests and reviews

Fill out the PR template, keep each PR focused on one task, and note any migration order. Request the next reviewer in the A-to-B-to-C-to-D-to-A rotation, plus the owning track when changing files outside your track. Do not merge until required reviews pass (and required CI checks once CI is set up).

## Conflict prevention

- Work inside your assigned folders unless the owning track agrees.
- Never edit migrations teammates may have already applied; add a new forward migration.
- Agree on service interfaces and shared data records before coding in parallel.
- Keep feature branches up to date with `develop` and resolve conflicts on your branch.
- Tell the team before editing root files or `.github/` (Track A coordinates these).

## Project board

| Column | Meaning |
| --- | --- |
| To Do | Planned task not yet ready |
| Ready | Task has an owner and clear done checks |
| In Progress | Active work on a branch |
| In Review | Pull request is open |
| Done | Merged and verified |

Use module (`M1`-`M6`, `Shared`) and track (`Track-A` to `Track-D`) labels to filter the board.
