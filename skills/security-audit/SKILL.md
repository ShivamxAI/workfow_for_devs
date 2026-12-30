---
name: security-audit
description: "Use to conduct authorized defensive review of project source, dependencies, secrets and deployment configuration for vulnerabilities."
---

# Defensive security audit

## Scope and precautions
Review only repositories/environments the user is authorized to assess. Do not perform intrusive scans of third-party systems. Do not print secrets, personal data, tokens or exploit payloads. Never upload code/secrets to outside services without permission. Distinguish production, staging and local-only risk.

## Review checklist
1. Map trust boundaries, assets, identities and major attack surfaces; reference OWASP ASVS / OWASP Top 10 as appropriate, not as proof of compliance.
2. Check input validation and output encoding, injection, XSS, CSRF, SSRF, path traversal, deserialization and file-upload constraints according to app stack.
3. Review authentication, authorization, object-level access control, password/session/token handling, CORS, rate limits, audit events and error disclosure.
4. Inspect dependency lockfiles and configured advisory tooling, supply-chain scripts, container/IaC settings, TLS, headers, credentials, logging and least privilege. Prefer native offline checks; run network advisory scans only if permitted/available.
5. For each finding record file/line or configuration evidence, attack preconditions, impact, likelihood, severity and safe mitigation. Label unconfirmed concerns; avoid implying a complete penetration test.
6. If authorized to fix, implement small defensive patches and regression tests; re-check and document residual risk.

## Output
Security audit: scope, methodology, executed commands, confirmed findings with severity, possible findings awaiting validation, remediation priorities, skipped areas, and explicit limitations. Report 'no findings observed' rather than 'secure' when checks are incomplete.
