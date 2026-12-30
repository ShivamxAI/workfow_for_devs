---
name: enforce-architecture
description: "Use to assess or improve application structure, module boundaries, separation of concerns and architectural consistency."
---

# Architecture enforcement

## Inputs
Read repository structure, manifest/dependencies, entry points, critical service paths, tests, existing ADRs and explicit architecture constraints. Identify language/framework and project size. Never impose one framework, rigid folder structure or microservices without a requirement.

## Review
1. Describe existing system using a short module map and data flow.
2. Compare actual directories with documented conventions and build-specific requirements. Look for circular imports, overly coupled layers, domain logic in views/controllers, duplicate utilities, unclear dependencies, configuration mixed with business logic, bloated modules, and unsafe boundaries.
3. Check contracts, data validation, error handling, configuration/secrets handling, and testability. For web apps examine client/server separation, domain/service/infrastructure boundaries where warranted.
4. Rate each finding by impact and migration cost. Recommend incremental changes preserving public behavior; provide an example proposed tree only if it improves clarity.
5. If authorized to edit, make minimal, reviewable patches, update imports/tests/docs and run available checks. Avoid sweeping rewrites without consent.

## Output
Architecture report: current topology, target principles (clearly marked proposed), violations with evidence paths/lines, risks, recommended remediation order, and any checks executed and their results. Call out repository parts inaccessible or unverified.
