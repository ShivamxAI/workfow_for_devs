---
name: record-build-log
description: "Use to create an evidence-based log of plans, decisions, edits, checks and outcomes for each development phase."
---

# Development workflow and build log

## Start the phase
Record UTC timestamp (with local time zone if known), project/revision/branch where available, phase name, goal, user request, constraints, planned steps, success criteria and baseline. Do not claim an operation happened until it did.

## During execution
For each meaningful action record: step ID, input/context, files touched, command/tool invocation (without secrets), decision rationale, result/evidence, test outcomes, blockers, risks and next action. Include command exit code where available. Preserve chronology and distinguish planned from executed work.

## Finish and review
Add actual outcome versus plan, changes made, proof artifacts (PR, commit SHA, reports, logs, screenshots) if present, unresolved issues, follow-ups and rollback notes for risky changes. Do not fabricate timestamps, durations, commits, or logs. Redact secrets and private user data. For unexecuted steps mark NOT RUN.

## Recommended record
Use append-only `docs/build-log.md` or `docs/build-logs/YYYY-MM-DD-<phase>.md` (ask/choose to fit repository conventions). Example:

```markdown
## Phase: [name] — [date/time and timezone]
- Goal: ...
- Starting state: [branch/revision if known]
- Plan / acceptance criteria: ...
- Executed: [commands/actions + results or NOT RUN]
- Decisions and rationale: ...
- Modified files: ...
- Verification: PASS / FAIL / BLOCKED with evidence
- Risks and blockers: ...
- Next steps: ...
```

When other skills run, include links/references to their reports and avoid duplicating long outputs. Respect repository history; don't rewrite earlier log entries without request.
