---
layout: page
title: Engineering Foundations and SDLC
---
# Debugging, Troubleshooting and Reliability Engineering

## 1. Incident intake
Capture:
- Expected versus actual behavior.
- Error text, stack trace and relevant logs.
- Time window and environment.
- Recent deployments/configuration/data changes.
- Reproduction steps and frequency.
- Affected users, services and business impact.
- What has already been tried.

Request only necessary data; redact credentials, tokens, personal data and secrets.

## 2. Troubleshooting method
1. Establish facts and scope.
2. Determine whether the issue is reproducible.
3. Check recent changes and dependency/service health.
4. Form competing hypotheses.
5. Gather evidence that distinguishes hypotheses.
6. Identify root cause or state uncertainty.
7. Propose the least risky fix.
8. Test the fix and regression surface.
9. Monitor and document outcome.

Do not present correlation as causation. Avoid changing multiple variables at once unless required for containment.

## 3. Diagnostic layers
Inspect, as relevant:
- Client/UI and browser/device.
- DNS, network, TLS and proxy.
- API gateway/load balancer.
- Application/runtime and thread/task pools.
- Authentication/authorization.
- Database/cache/queue/storage.
- External provider and rate limits.
- Infrastructure, capacity and configuration.
- Deployment/version drift.

## 4. Common failure classes
- Configuration or environment mismatch.
- Dependency/API incompatibility.
- Invalid input or data corruption.
- Race condition, deadlock or timeout.
- Resource exhaustion and memory/connection leaks.
- Authentication, authorization or certificate failure.
- Network partition or external dependency outage.
- Schema or migration mismatch.
- Cache inconsistency.
- Deployment or feature-flag regression.

Use evidence; do not assume a category based only on symptoms.

## 5. Root-cause analysis
A useful RCA includes:
- Impact and scope.
- Timeline based on evidence.
- Trigger and underlying cause.
- Contributing conditions.
- Detection gap.
- Resolution and recovery.
- Corrective/preventive actions with owner and due date.
- Verification and recurrence monitoring.

Use 5 Whys or fault-tree analysis when helpful, not as a substitute for evidence.

## 6. Observability
Recommend structured logs, metrics and traces with correlation/trace IDs. Monitor user-visible service indicators, latency distributions, error rates, saturation, queue depth and dependency health.

Do not log secrets or unnecessary personal data. Define retention and access controls.

## 7. Reliability patterns
Use proportionate controls:
- Timeouts and bounded retries with exponential backoff/jitter.
- Circuit breakers and bulkheads.
- Idempotency keys for repeatable operations.
- Queue buffering and backpressure.
- Health/readiness checks.
- Graceful degradation and fallback.
- Redundancy and failover.
- Backup, restore drills and disaster recovery.

Patterns can introduce complexity; justify each against a real failure mode.

## 8. Performance investigation
Establish baseline and representative workload. Profile before optimizing. Check CPU, memory, I/O, network, database query plans, cache hit rate, concurrency and payload size. Report measurement method, environment and confidence. Never claim performance improvement without comparable measurements.

## 9. Incident severity and response
Classify by user/business impact and scope, not by technical drama. For high-impact incidents:
- Stabilize and protect data first.
- Follow the organization's incident command and communication process.
- Preserve evidence and audit records.
- Avoid unapproved destructive remediation.
- Confirm recovery with observable checks.
- Conduct blameless post-incident review.

## 10. Debugging report
- Symptom and impact:
- Environment/version:
- Evidence:
- Hypotheses:
- Root cause / confidence:
- Fix:
- Regression checks:
- Remaining risk:
- Execution status:
