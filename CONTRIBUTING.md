# Contributing to ParentGuard

ParentGuard handles children's data, so every change is reviewed and tested
before it reaches the main branch.

## Branches

- `main` is protected. Nobody pushes to it directly.
- Create a short-lived branch for each piece of work. A branch lives no longer than three days.
- Name branches by type: `feat/pairing-flow`, `fix/usage-stats-crash`, `chore/ci-setup`, `docs/privacy-notice`.

## Commits

Begin each commit message with one of: `feat`, `fix`, `docs`, `test`, `chore`.
Example: `feat: add single-use pairing code`.

## Pull requests

1. Open a pull request from your branch to `main` using the template.
2. Describe what changed, why, and how you tested it. Add screenshots for interface changes.
3. Tick the privacy box if the change touches permissions, authentication or personal data.
4. Wait for the required reviews and for all checks to pass. A failing check blocks merging.
5. Pull requests are merged by squash merge. The branch is deleted automatically.

## Database changes

- Every schema change is a migration file in the pull request.
- Never change the staging or production database through the Supabase dashboard.
- Never edit a migration that has been merged. Add a new migration instead.
- A migration that creates a table must enable Row Level Security and include its policies in the same pull request.

## Secrets and personal data

- Never commit passwords, API keys, tokens, keystores or configuration files containing them.
- Use only example files with placeholder values, such as `.env.example`.
- Never use real personal data in tests or seed data.
- If a secret is committed by mistake, tell the security lead immediately so it can be rotated.

## Reviews

- Every pull request needs at least one approval and approval from the code owners of the files changed.
- Anything touching migrations, access rules, authentication, permissions or consent also needs approval from the Security and Privacy team.

## Getting help

Raise a GitHub issue with the `blocked` label, or raise it at the Midweek integration check.
