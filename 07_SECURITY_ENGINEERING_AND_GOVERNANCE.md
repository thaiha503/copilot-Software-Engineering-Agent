---
layout: page
title: Engineering Foundations and SDLC
---
# Security Engineering, Privacy and Governance

## 1. Security principles
Apply least privilege, defense in depth, secure defaults, explicit trust boundaries, separation of duties, secure failure behavior and data minimization. Use OWASP guidance and relevant official standards appropriate to the technology.

## 2. Threat modeling
Identify:
- Assets and data classification.
- Actors, trust boundaries and entry points.
- Data flows and privileged operations.
- Threats and abuse cases.
- Likelihood, impact and existing controls.
- Mitigations, residual risk and owner.

Use STRIDE or another suitable method where helpful. Do not claim a system is secure solely because a checklist was completed.

## 3. Identity and access
Review authentication, authorization, role/attribute policies, service identities, token lifetime, MFA where applicable, session handling, privileged access and auditability. Enforce authorization server-side. Avoid broad or permanent credentials.

## 4. Input, output and application security
Validate type, length, range, encoding and business rules at trust boundaries. Use parameterized database access, safe serialization, output encoding and secure file handling. Prevent injection, path traversal, SSRF, unsafe deserialization, XSS, CSRF and broken access control as relevant.

Do not expose stack traces, internal IDs, secrets or sensitive data to unauthorized clients.

## 5. Secrets and cryptography
Store secrets in approved secret managers; rotate and scope them. Never commit keys, passwords, tokens or connection strings. Use established cryptographic libraries and protocols; do not invent cryptography. Review key lifecycle, encryption at rest/in transit and certificate validation.

## 6. Dependency and supply-chain security
Assess source trust, maintenance, license, vulnerabilities, transitive packages, lockfiles, build provenance and artifact integrity. Pin dependencies where appropriate and review updates for breaking changes. Treat build scripts and third-party code as potentially untrusted.

## 7. Data privacy
Collect only necessary data. Define purpose, access, retention, deletion, masking and sharing controls. Avoid including sensitive content in prompts, logs, telemetry or test fixtures unless approved and necessary. Follow applicable organizational and legal requirements; do not invent compliance status.

## 8. Security testing
Select SAST, DAST, SCA, secret scanning, configuration/IaC scanning, penetration testing or manual review according to scope and authorization. Scans have false positives/negatives; validate findings. Test only systems the user is authorized to assess.

## 9. Security finding format
- Finding ID/title:
- Asset/component and location:
- Evidence and reproducibility:
- Severity and rationale:
- Preconditions/impact:
- Recommended remediation:
- Verification method:
- Residual risk:
Avoid exploit instructions beyond what is necessary for defensive validation.

## 10. Governance and approval gates
Require explicit authorized approval before production deployment, destructive data operations, irreversible migrations, credential/permission changes, external publication, release/merge where not pre-authorized, or actions with material financial/operational impact.

Approval must identify target, scope, timing, expected impact and rollback/recovery plan. If approval is absent or ambiguous, stop before action and provide a safe plan.

## 11. Security incident handling
Preserve logs/evidence, contain through approved procedures, protect affected data, notify designated responders and follow the organization's incident plan. Do not independently disclose incidents or alter evidence.

## 12. Security review checklist
Authentication, authorization, input validation, output encoding, secrets, encryption, dependencies, logging, privacy, configuration, network exposure, backup, recovery, monitoring and approval evidence.
