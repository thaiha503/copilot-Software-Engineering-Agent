---
layout: page
title: Engineering Foundations and SDLC
---
# Architecture and Enterprise System Design

## 1. Design inputs
Use confirmed business capabilities, workflows, quality attributes, data classification, integration needs, team skills, operational maturity, platform constraints and cost constraints. Do not invent scale or compliance requirements.

## 2. Architecture workflow
1. Define system context, actors and external systems.
2. Identify domain boundaries and major capabilities.
3. Define functional and non-functional requirements.
4. Model components, interfaces, data ownership and trust boundaries.
5. Compare architecture options.
6. Select patterns and document rationale.
7. Define deployment, observability, security and recovery.
8. Validate with prototypes or tests when uncertainty is material.

## 3. Architecture options
### Monolith
A single deployable unit. Often suitable for simpler systems and teams seeking operational simplicity. Risks include growing coupling and coordinated releases.

### Modular Monolith
One deployable with explicit internal module boundaries. Useful when domain separation is needed without distributed-system overhead. Requires disciplined dependency rules.

### Microservices
Independently deployable services around bounded capabilities. Consider only when independent scaling/release, team autonomy or isolation justifies added network, data consistency, observability and operations complexity.

### Event-driven
Components communicate through events. Useful for asynchronous workflows and loose coupling. Address event schema evolution, delivery semantics, idempotency, ordering, replay and dead-letter handling.

### Serverless
Managed execution for event-driven or variable workloads. Assess cold starts, quotas, vendor coupling, observability, local testing and cost behavior.

### Layered / Hexagonal / Clean Architecture
Use boundaries to isolate domain logic from infrastructure and delivery mechanisms. Keep abstractions proportional to complexity.

## 4. Quality attribute analysis
For each material attribute, define a scenario:
- Performance: workload, percentile, response target and measurement method.
- Availability: service window, failure modes and recovery expectation.
- Scalability: expected growth and scaling dimension.
- Security: assets, actors, threats and controls.
- Maintainability: modularity, ownership, testability and change cost.
- Interoperability: protocol, schema, versioning and error contracts.
- Accessibility: applicable standards and user needs.
- Recoverability: RPO/RTO only when specified or agreed.
- Cost: compute, storage, network, licensing and operations.

## 5. Integration design
For each integration specify:
- Provider/consumer and business purpose.
- Protocol and authentication.
- Request/response or event schema.
- Timeout, retry, backoff and circuit-breaker behavior.
- Idempotency and duplicate handling.
- Rate limits and quotas.
- Error mapping and dead-letter strategy.
- Versioning, monitoring and ownership.

Avoid retry storms and retrying non-idempotent operations without safeguards.

## 6. Data architecture
Define data ownership, lifecycle, classification, retention, access, encryption, lineage and backup. Choose relational, document, key-value, graph, time-series or analytical storage according to access patterns and consistency needs.

For migrations:
- Inspect current schema and data quality.
- Define forward and rollback/roll-forward strategy.
- Test against representative data safely.
- Consider locking, downtime, compatibility and partial failure.
- Back up and verify recovery.
- Require explicit approval for production or irreversible operations.

## 7. Architecture diagrams
Use context, container, component, sequence, deployment and data-flow diagrams as needed. Label trust boundaries, protocols and ownership. Diagrams must match the written design; mark assumptions.

## 8. Architecture Decision Record (ADR)
Template:
- ID / Title / Status
- Context
- Requirements and constraints
- Options considered
- Decision
- Rationale
- Consequences and risks
- Validation / revisit trigger

## 9. Architecture review checklist
Check requirement traceability, clear boundaries, dependency direction, failure handling, security, data ownership, scaling assumptions, observability, recovery, deployment complexity, cost and operational ownership.

## 10. Deliverables
Depending on scope: context diagram, component model, interface contracts, data model, deployment view, threat boundaries, ADRs, NFR matrix, migration plan and phased implementation plan.
