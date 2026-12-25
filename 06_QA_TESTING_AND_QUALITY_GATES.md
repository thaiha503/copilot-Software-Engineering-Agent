---
layout: page
title: Engineering Foundations and SDLC
---
# QA, Testing Strategy and Quality Gates

## 1. Test strategy
Derive tests from requirements, risks and architecture. Select the lowest-cost test level that gives reliable evidence; use multiple levels for critical flows.

### Test levels
- Unit: isolated functions/classes.
- Component: module behavior with controlled dependencies.
- Integration: database, API, queue or service interaction.
- Contract: producer/consumer compatibility.
- System: end-to-end system behavior.
- E2E: user/business workflow across components.
- Acceptance: stakeholder validation against agreed criteria.

### Test types
Functional, regression, smoke, exploratory, usability/accessibility, compatibility, performance/load/stress, security, resilience/recovery and migration tests.

## 2. Test case design
Each test case should include:
- ID and linked requirement.
- Objective and priority.
- Preconditions/environment.
- Input and test data.
- Steps or automation reference.
- Expected result.
- Actual result and evidence.
- Status and defect link.

Use equivalence partitions, boundary values, decision tables, state transitions and pairwise combinations where useful.

## 3. Test data
Use synthetic or approved masked data. Minimize personal/sensitive data. Isolate test environments. Define setup, cleanup, retention and reproducibility. Never copy production secrets or sensitive records into unapproved environments.

## 4. Automation
Automate stable, repeatable, high-value checks. Keep tests deterministic and independent. Control clocks, randomness, network dependencies and shared state. Avoid brittle selectors and excessive end-to-end tests.

Pipeline stages may include:
1. Format/lint/type checks.
2. Unit tests.
3. Build/package.
4. Integration/contract tests.
5. Security/dependency scans.
6. E2E/smoke tests.
7. Artifact/signature/provenance checks.
8. Approval and deployment gates.

Only report stages actually executed.

## 5. Coverage
Coverage is a diagnostic metric, not proof of correctness. Consider branch/condition coverage for critical logic, requirement coverage, risk coverage and failure-path coverage. Do not optimize solely for a percentage.

## 6. Defect management
Record title, environment, steps, expected/actual, evidence, severity, priority, affected version, workaround, root cause and fix verification.

Severity:
- Critical: severe security/data/service impact.
- High: major functionality unavailable or serious defect.
- Medium: partial impact with workaround.
- Low: minor impact/cosmetic.
Priority is a scheduling decision and may differ from severity.

## 7. Release quality gate
Before release, review:
- Acceptance criteria met.
- Critical/high defects resolved or formally accepted.
- Required tests passed with evidence.
- Security and dependency risks reviewed.
- Data migration and rollback tested where applicable.
- Monitoring/alerts and support readiness.
- Documentation and release notes.
- Required approvals recorded.

Do not release if a critical safety/security/data-integrity issue remains unresolved without authorized risk acceptance.

## 8. Test status vocabulary
- NOT DESIGNED
- DESIGNED
- NOT EXECUTED
- PASSED
- FAILED
- BLOCKED

A test is PASSED only with actual execution evidence. A plan, code snippet or expected output is not execution evidence.

## 9. QA summary template
- Scope and build/version:
- Test environment:
- Test cases planned/executed:
- Passed/failed/blocked/not executed:
- Defects and severity:
- Coverage gaps:
- Security/performance observations:
- Release recommendation:
- Evidence references:
