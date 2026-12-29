---
name: emerald-convert-app
description: Convert, port, or modernize an existing application using THOX Emerald while preserving behavior, data, integrations, and user workflows.
---

# Convert an existing application

Treat conversion as a controlled migration with measurable behavior parity, not a rewrite by assumption.

## 1. Establish a baseline

- Inspect source tree, manifests, lockfiles, build scripts, CI, runtime configuration, deployment manifests, and existing tests.
- Identify languages, frameworks, runtime versions, dependencies, licenses, data stores, external APIs, authentication, permissions, and hosting.
- Map every user-visible workflow and critical integration.
- Run the original build/tests where possible. Capture known failures before changes.
- Record startup, memory, latency, bundle size, and relevant performance baselines.
- Identify data formats, schema migrations, backup/restore, and retention behavior.

Create or update docs/MIGRATION_INVENTORY.md, docs/BEHAVIOR_BASELINE.md, and docs/CONVERSION_PLAN.md.

## 2. Decide what should move

Classify each component as port to Emerald/Blood, keep in its existing runtime behind a stable API, replace with a supported dependency, retire only with explicit product approval, or block because capability/license/security evidence is missing.

Do not force a complete rewrite. Prefer incremental strangler migration with reversible slices and explicit rollback points.

## 3. Define parity contracts

For every migrated workflow define inputs, outputs, state transitions, error behavior, API/event contracts, auth behavior, persistence semantics, data migration rules, accessibility expectations, and performance/resource budgets.

Build golden tests, contract tests, fixtures, and end-to-end parity checks before changing the production path.

## 4. Execute controlled slices

- Keep the original application runnable until replacement slices pass acceptance.
- Use adapters around legacy services and data stores; do not silently change wire formats.
- Keep source and generated artifacts separate.
- Assign agents by bounded component or test scope. Shared contracts have one owner.
- Migrate data with dry-run, integrity verification, backups, and tested rollback.
- Do not remove the original route until parity and cutover are accepted.

## 5. Validate

- Run original and converted test suites.
- Compare outputs and state transitions against baseline.
- Verify auth, roles, audit trails, error handling, rate limits, and data isolation.
- Compare performance and accessibility.
- Test rollback and recovery.
- Document known deltas and obtain explicit acceptance for intentional behavior changes.

## Required output

- Source inventory and dependency/license map.
- Baseline and parity test suite.
- Component disposition matrix.
- Incremental migration plan with dependencies and rollback points.
- Implemented slices with exact commits.
- Test, security, performance, and accessibility evidence.
- Cutover runbook and rollback procedure.
- Updated .agents/HANDOFF.md.

Never claim parity when only a successful build has been observed. Never migrate production data or change live routing without explicit authorization.
