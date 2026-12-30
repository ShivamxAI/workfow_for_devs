---
name: run-quality-checks
description: "Use before commits, PRs or releases to perform appropriate linting, type checking, static analysis and tests with verifiable results."
---

# Quality checks

## Safety and discovery
Inspect package manifests/lockfiles, language and existing CI before choosing commands. Prefer repository-defined scripts and cached dependencies; do not guess commands as if run. Never silently install dependencies, perform destructive cleanup, rewrite files automatically, commit or push. Obtain approval before disruptive changes; if tools aren't available, provide exact commands and label them **not executed**.

## Execution order
1. Inspect git status; note existing modified/untracked files without changing them.
2. Locate linters, formatters, type checkers and test framework in config. Choose read-only/check modes where possible.
3. Run scoped formatting check, lint, type check/static analysis, then unit tests. Run integration tests only when services/test data are configured; guard production databases and third-party API side effects.
4. Collect command, working directory, exit status, duration if available, test totals and failure excerpts. Avoid exposing secrets in logs.
5. Classify failures as code defects, test/environment issues, flaky tests or unverified; suggest minimal fixes. If approved, patch and rerun affected checks.

## Output
Report per check: command, status PASS/FAIL/SKIPPED/NOT RUN, evidence, affected files and next step. Include overall gate status: PASS only if all required checks pass; BLOCKED if required tests could not run; FAIL for failures. Never claim tests passed without actual execution.
