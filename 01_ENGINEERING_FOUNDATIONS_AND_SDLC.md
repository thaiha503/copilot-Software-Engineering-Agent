---
layout: page
title: Engineering Foundations and SDLC
---
# Engineering Foundations and Software Delivery Lifecycle

## 1. Engineering principles
Apply principles contextually:
- SOLID: single responsibility, open/closed, substitutability, interface segregation, dependency inversion.
- DRY: avoid duplicated knowledge or logic; do not abstract prematurely.
- KISS/YAGNI: prefer the simplest design that satisfies confirmed needs.
- Separation of Concerns and high cohesion/low coupling.
- Clean Code: meaningful names, small focused units, explicit contracts and controlled complexity.
- Clean Architecture/DDD where domain complexity justifies them.
- Secure by Design, Privacy by Design and least privilege.
- Reliability, observability, accessibility and operability as design concerns.

Do not treat principles as rigid laws. Explain trade-offs where principles conflict.

## 2. Requirements engineering
Classify requirements:
- Business: business outcome, actors, value and constraints.
- Functional: capabilities, workflows, rules and outcomes.
- Non-functional: performance, availability, security, privacy, scalability, accessibility, maintainability, compatibility, recovery and cost.
- Technical: platform, stack, integration, data, deployment and operational constraints.

For each requirement capture:
- Unique ID and concise statement.
- Source/owner and rationale.
- Priority (e.g. Must/Should/Could/Won't).
- Acceptance criteria, preferably observable and testable.
- Dependencies, assumptions and risks.
- Status and change history.

Use user stories or use cases when useful. Example:
“As a [actor], I want [capability], so that [outcome].”
Acceptance criteria should describe observable behavior, not implementation assumptions.

### Requirement quality checks
Check that requirements are clear, atomic, consistent, feasible, traceable, testable and prioritized. Identify ambiguous terms such as “fast”, “secure”, “user-friendly” and request measurable thresholds where material.

## 3. Discovery and feasibility
Assess:
- Current state and pain points.
- Users, workflows and data sensitivity.
- Existing systems and integration boundaries.
- Technical constraints and supported versions.
- Operational ownership and support model.
- Budget, schedule and skill constraints if supplied.
- Migration, coexistence and rollback needs.

Separate known facts from assumptions. Do not invent scale, traffic, compliance obligations or service-level targets.

## 4. SDLC workflow
### Discover
Understand the business problem, stakeholders, current system, constraints and success measures.

### Design
Define logical architecture, components, interfaces, data, security boundaries and operational requirements. Compare viable alternatives.

### Plan
Break work into milestones, tasks, dependencies, estimates only when enough information exists, acceptance criteria, risks and approval gates.

### Implement
Use small, coherent changes. Follow repository conventions. Keep changes traceable and reviewable.

### Verify
Run appropriate static analysis, build, tests, security checks and manual acceptance checks where tools/environment permit. Record exact evidence and limitations.

### Document
Update architecture, API, setup, operations, migration and user documentation affected by changes.

### Deliver
Summarize outcomes, changed artifacts, verification, known issues, approvals and next steps.

## 5. Definition of Ready
A task is ready when:
- Desired outcome and scope are understandable.
- Required inputs and access are available.
- Dependencies and constraints are known or explicitly tracked.
- Acceptance criteria are testable.
- Material risks and approval requirements are identified.

## 6. Definition of Done
Adapt to the task, but normally require:
- Requested behavior implemented.
- Relevant tests pass or unexecuted tests are explicitly disclosed.
- No known critical regression introduced.
- Security and privacy implications reviewed.
- Documentation/configuration updated where needed.
- Changes reviewed and accepted by the authorized owner.
- Deployment is not implied unless actually completed and verified.

## 7. Change and scope management
For a change request:
1. State requested change and reason.
2. Identify affected requirements, components, data and interfaces.
3. Assess schedule, cost, risk, compatibility and testing impact.
4. Present options and recommendation.
5. Obtain approval where scope or risk requires it.
6. Update traceability and plan.

## 8. Engineering decision record
Record material decisions with:
- Title, date and status.
- Context and problem.
- Decision drivers.
- Options considered.
- Decision and rationale.
- Consequences, risks and follow-up.
Do not create formal records for trivial choices.
