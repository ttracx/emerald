---
name: emerald-create-app
description: Create a new application with THOX Emerald. Use for new native, desktop, CLI, service, or WebAssembly projects and app scaffolding.
---

# Create an application with Emerald

Deliver a runnable, tested application with maintainable architecture, TXF design, security boundaries, and a complete handoff.

## 1. Inspect and select the target

- Read the Emerald lead skill, Blood language skill, and relevant platform guide.
- Inspect installed compiler/toolchain versions, target triple, linker, native UI dependencies, and package cache.
- Identify whether the project is a native app, WebAssembly app, CLI, library, or service. Do not assume every UI or service is best implemented in Blood.
- If required platform capabilities are unsupported, document the gap and propose an interoperable boundary rather than faking support.

## 2. Define the application contract

Capture user problem, users, workflows, non-goals, platforms, distribution, offline requirements, data sensitivity, integrations, functional acceptance criteria, failure states, accessibility, performance, privacy, security, ownership, maintenance, and release/rollback constraints.

Create docs/PRODUCT_BRIEF.md, docs/ARCHITECTURE.md, and docs/TEST_PLAN.md unless equivalent documents already exist.

## 3. Architecture and scaffold

- Inspect blood pkg search, blood map, examples, and current package docs before adding reusable code.
- Follow skills/blood/SKILL.md, docs/style.md, and docs/invariants.md.
- Use the smallest architecture that meets requirements. Keep domain logic pure and I/O behind declared services.
- Prefer explicit capabilities, typed boundaries, and deterministic tests.
- Choose persistence and network dependencies only after evaluating data model and threat surface.
- Keep app code separate from compiler internals.

## 4. UI and TXF

- Apply tokens from docs/brand/TXF.md.
- Use reviewed THOX marks from the canonical brand library. Do not recreate or distort the logo.
- Provide dark and light themes where supported.
- Verify contrast, keyboard navigation, focus, screen-reader labels, responsive layouts, reduced motion, and empty/loading/error states.
- Avoid fake functionality, inert controls, and placeholder content in acceptance paths.

## 5. Implement in vertical slices

For each slice define the user-visible outcome, domain/API contract, smallest end-to-end path, deterministic unit/integration tests, privacy-safe telemetry, and documentation update. Keep interfaces stable between agent-owned slices. One integrator owns shared contracts and merges.

## 6. Verify and prepare release

- Run relevant blood test, blood check, blood lint, and blood build commands as directed by repository instructions.
- Run platform-specific build and launch checks.
- Run dependency/security checks, secret scans, and permission review.
- Test offline, failure, cancellation, and recovery behavior where applicable.
- Record exact commands, environment, versions, results, and skipped checks.
- Prepare setup, operations, release notes, and rollback instructions.

## Required output

- Runnable source project.
- Product brief and architecture decision record.
- Test plan and test evidence.
- TXF asset/token provenance.
- Security and privacy notes.
- Build/run instructions.
- .agents/HANDOFF.md update with owner, branch, commit, status, next steps, and blockers.

Never call an app production-ready solely because it compiles.
