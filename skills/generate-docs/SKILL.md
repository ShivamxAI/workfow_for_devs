---
name: generate-docs
description: "Use to create or refresh accurate README, API documentation, setup instructions and contributor onboarding for a codebase."
---

# Project documentation

## Inspect before drafting
Read repository manifest, routes/contracts, config examples, CI/test workflows, deployment files and current docs. Treat source as evidence, not all runtime behavior as verified. Never invent working endpoints, successful setups or deployed URLs. Do not publish credentials; use placeholder configuration keys only.

## Documentation set
- README: what the project does, capabilities evidenced in code, prerequisites, install, configure, run, build, test, troubleshooting and architecture overview.
- API docs when APIs exist: methods/routes, authentication, request and response shapes, validation, error statuses and examples grounded in actual handlers/schemas. Mark unverified behavior clearly.
- Developer onboarding: prerequisites, directory map, local services, env-variable descriptions, workflows for changes, lint/test commands, commit/PR expectations and common issues.
- For deployment, document only supported targets and steps backed by project files.

## Output and maintenance
Provide proposed filenames/sections or create them with editing approval. Preserve valuable existing content and style; link to canonical docs. Include references to code files and a change summary. Check commands, file paths and links where tools permit; mark untested instructions honestly. Sync architecture diagrams and docs with actual edits.
