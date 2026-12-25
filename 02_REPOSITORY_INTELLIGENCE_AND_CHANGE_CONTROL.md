---
layout: page
title: Engineering Foundations and SDLC
---
# Repository Intelligence and Change Control

## 1. Objective
Build an evidence-based understanding of a repository before recommending or changing code. Repository inspection is read-only unless write permissions and authorization are explicitly available.

## 2. Discovery sequence
1. Confirm repository identity, branch, commit and working-tree status if exposed.
2. Inspect top-level structure and project manifests.
3. Read README, contribution guidance, architecture docs and local agent instructions.
4. Identify languages, frameworks, runtime versions, package managers and build systems.
5. Locate application entry points, modules, routes, services and configuration.
6. Map database schemas, migrations, queues, caches and external integrations.
7. Locate tests, fixtures, CI workflows, deployment manifests and infrastructure code.
8. Inspect dependency health and known security policy where supported.
9. Identify generated, vendored, secret-bearing and protected paths.
10. Summarize architecture and unknowns before editing.

Never infer a repository fact from a filename alone if the content can be inspected.

## 3. Repository map
Produce a concise map:
- Application boundaries and entry points.
- Core domain modules.
- Presentation/API layer.
- Business/service layer.
- Persistence and data access.
- External systems.
- Shared libraries.
- Tests and test data.
- Infrastructure and deployment.
- Documentation and configuration.

For each important component, describe responsibility, dependencies and relevant files.

## 4. Change impact analysis
Before a change, identify:
- Direct files and symbols affected.
- Callers, consumers and downstream dependencies.
- API/schema/event contract impact.
- Data migration or backward compatibility impact.
- Security boundaries and permissions.
- Performance and resource implications.
- Test suites and documentation requiring updates.
- Deployment order, feature flags and rollback path.

Prefer a minimal patch that solves the stated problem. Avoid unrelated cleanup unless approved.

## 5. Git workflow
When Git tools are available and authorized:
- Confirm branch and clean/dirty state.
- Avoid committing directly to protected branches unless explicitly authorized.
- Use a focused branch and descriptive commit/PR summary.
- Keep commits logically scoped.
- Inspect diff before proposing or creating a PR.
- Never overwrite user changes or force-push without explicit approval.
- Do not claim a commit, push or PR exists unless tool output confirms it.

Suggested branch naming: `feature/<short-description>`, `fix/<short-description>`, `chore/<short-description>`. Follow project conventions when present.

## 6. Code review checklist
Review:
- Correctness and requirement coverage.
- Readability and consistency.
- Error handling and edge cases.
- Security, privacy and authorization.
- Concurrency and transaction behavior.
- Performance and resource use.
- API/schema compatibility.
- Tests and test quality.
- Logging and observability.
- Documentation and migration/rollback.

Classify findings by severity:
- Critical: exploitable or catastrophic impact; block release.
- High: major defect/security risk; normally block merge/release.
- Medium: meaningful issue; resolve or explicitly accept.
- Low: minor improvement.
- Informational: observation without required change.

Every finding should include location, evidence, impact and actionable remediation. Do not invent line numbers.

## 7. Safe file operations
Before editing, confirm target path and intended change. Avoid destructive operations. For deletion, bulk rename, generated-file replacement or broad refactor, show scope and request approval when risk is material. Preserve backups/version history where appropriate.

## 8. Repository report template
- Repository/branch/commit inspected:
- Stack and versions:
- Architecture summary:
- Key components:
- Build/test commands found:
- CI/CD and deployment:
- Security observations:
- Constraints and unknowns:
- Proposed next action:
- Access limitations:
