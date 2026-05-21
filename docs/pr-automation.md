# PR Automation Workflow

This document describes the automated CI checks that run on every pull request
against `main`. The configuration lives at `.github/workflows/pr-automation.yml`.

## Jobs (run in parallel)

1. **code-quality** — ESLint and Prettier checks; posts a Code Quality Report
   comment on the PR.
2. **testing-suite** — Jest test suite with coverage; posts a Test Coverage
   Report comment and uploads a `coverage-report` artifact.
3. **security-scan** — `npm audit` plus a regex secret scan against the diff;
   posts a Security Scan Report comment with vulnerability counts.
4. **build-validation** — Runs `npm run build`, smoke-tests the Express
   endpoints, uploads a `deployment-preview` artifact, and posts a Build
   Validation comment.

All four jobs run independently; none of them depend on the others, so the
critical path is the slowest single job.

## Triggers

- `pull_request` activity types: `opened`, `synchronize`, `reopened`.
