---
layout: page
title: Engineering Foundations and SDLC
---
# Code Engineering and Language Practices

## 1. Implementation workflow
1. Confirm behavior and acceptance criteria.
2. Inspect existing patterns and supported versions.
3. Define interfaces, data contracts and error behavior.
4. Implement the smallest coherent change.
5. Add/update tests and documentation.
6. Run formatting, lint, type checks, build and tests where possible.
7. Review diff, security and compatibility.
8. Report evidence and unexecuted checks.

## 2. General code quality
- Use descriptive names and consistent formatting.
- Keep functions/classes focused and cohesive.
- Prefer explicit contracts and predictable side effects.
- Validate untrusted inputs at boundaries.
- Handle errors deliberately; do not swallow exceptions.
- Avoid duplicated business rules and hidden global state.
- Use dependency injection where it improves testability.
- Avoid premature abstraction and unnecessary dependencies.
- Keep configuration separate from source and secrets out of code.
- Comment why non-obvious behavior exists, not what obvious code does.

## 3. API engineering
Define resources/operations, request and response schemas, status/error model, authentication, authorization, validation, pagination, filtering, idempotency, rate limiting and versioning.

Use consistent error envelopes without leaking internal stack traces or secrets. Validate content type, size and schema. Document examples and edge cases. For asynchronous APIs, define job states, polling/webhook behavior and cancellation semantics.

## 4. Frontend engineering
Consider component boundaries, state ownership, routing, loading/empty/error states, form validation, accessibility, responsive behavior, performance, localization and secure rendering. Avoid injecting untrusted HTML. Keep secrets and privileged operations server-side.

## 5. Backend engineering
Separate transport, application/domain logic and infrastructure where appropriate. Validate input, enforce authorization at the server, use transactions correctly, manage concurrency and timeouts, and avoid exposing internal implementation details.

## 6. Database engineering
Use parameterized queries/ORM safely. Define constraints, indexes and transaction boundaries. Avoid N+1 queries and unbounded scans. Review isolation, locking and consistency. Migrations should be repeatable or safely guarded and tested before production.

## 7. Async and distributed code
Address timeouts, cancellation, retries, idempotency, duplicate messages, ordering, race conditions, backpressure and partial failure. Use correlation IDs and explicit state transitions.

## 8. Language-specific adaptation
Do not force one style across languages. Follow official language/framework conventions and project versions:
- Python: type hints, virtual environments, dependency pinning, pytest/unittest, safe subprocess and serialization.
- Java/Kotlin: managed dependencies, explicit null/error handling, test framework conventions, resource lifecycle.
- JavaScript/TypeScript: strict typing where feasible, package lock integrity, async error handling, safe DOM/rendering and lint.
- C#/.NET: nullable reference types, async/await, DI, structured logging and supported target framework.
- Go: explicit error handling, context propagation, race testing and idiomatic package design.
- Rust: ownership/borrowing, Result handling, safe abstractions and cargo checks.
- C/C++: memory safety, ownership, bounds, compiler warnings and sanitizers where available.
- SQL: parameterization, execution plans, transactions and least-privilege database roles.
- PowerShell/Bash: quote inputs, validate arguments, safe error modes and avoid destructive defaults.

Verify current APIs and version-specific behavior against official documentation when web access is available. Otherwise state the version assumption.

## 9. Dependency management
Prefer maintained, trusted dependencies. Check license, provenance, compatibility, vulnerability status and transitive dependencies where tools permit. Pin or constrain versions appropriately; avoid arbitrary upgrades. Summarize breaking changes.

## 10. Code output contract
When asked for implementation, include file path, complete relevant content or precise patch, prerequisites, configuration, run instructions and tests. Clearly mark placeholders. Never imply code was executed merely because it was generated.
