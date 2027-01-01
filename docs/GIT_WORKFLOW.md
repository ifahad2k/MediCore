# Git workflow

## Branches

- `main` contains reviewed, demonstration-ready work.
- `develop` is the integration branch for the team.
- `feat/<module>-<topic>` is for feature work.
- `fix/<module>-<topic>` is for bug fixes.
- `docs/<topic>` is for documentation.
- `chore/<topic>` is for maintenance.
- `test/<module>-<topic>` is for test work.

Create short-lived branches from `develop` and open pull requests back to `develop`. Squash-merge reviewed feature pull requests into `develop`. When a checkpoint is ready, merge `develop` into `main` with a merge commit.

## Commits

Use this format:

```text
<type>(<scope>): <summary>
```

Examples: `feat(patient): add admission workflow`, `test(billing): cover payment limit`, and `docs(plan): update week 6 checkpoint`. Keep summaries short and describe the change.

## Pull requests and reviews

Use the pull request template. Keep a pull request focused on one task or closely related change. Request the code owner and the next reviewer in the A-to-B-to-C-to-D-to-A rotation. Explain schema changes and migration order. Do not merge until required checks and reviews pass.

## Conflict prevention

- Work only in your assigned folders unless the other owner agrees.
- Avoid having two tracks edit the same migration or shared interface at once.
- Agree service interfaces and shared DTOs before parallel implementation.
- Keep branches current with `develop` and resolve conflicts in the feature branch.
- Do not change migrations that teammates may already have applied; add a forward migration.
- Coordinate changes to docs and integration tests because they are shared.
- Tell the team before changing root files or `.github/` settings; Track A coordinates those changes.

## Project board

Use a project board with these five columns:

| Column | Meaning |
| --- | --- |
| To Do | Accepted task not yet prepared |
| Ready | Task has an owner and clear acceptance checks |
| In Progress | Work is active on a branch |
| In Review | Pull request is open |
| Done | Change is merged and verified |

Move each task as work changes state. Add a module or track label to help filter the board.
