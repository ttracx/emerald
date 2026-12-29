# Emerald roadmap

## Direction

Turn the existing Blood fork into a THOX TXF-native engineering platform with reliable native/WebAssembly foundations and agentic application delivery workflows.

## Phase 0: fork baseline and identity

- [x] Existing fork at ttracx/emerald, default branch dev.
- [x] Preserve upstream compiler, language, and MIT license baseline.
- [x] Define TXF 5.1 brand mapping and record token-pack metadata separately.
- [x] Add Emerald engineering plugin and agent handoff contracts.
- [x] Define Emerald software product-experience requirements from Quiet Precision.
- [x] Author a reusable TXF 5.1 software token profile and Quiet Precision component kit in `pkg/ui`.
- [x] Compile the component showcase and look at it on macOS.
- [ ] Verify its keyboard, screen-reader, high-contrast and reduced-motion behavior.
- [ ] Validate the component kit in a real application and promote reusable learnings through the TXF governance process.
- [ ] Apply approved THOX identity assets and canonical TXF theme tokens across remaining Emerald-owned site, editor, documentation, and distributable UI surfaces.
- [ ] Add brand regression checks to CI.

## Phase 1: developer experience

- [x] Add an `emerald` command that runs the `blood` compiler underneath. The compiler, file extension and package names stay Blood's; see [the decision log](emerald/DECISIONS.md).
- [x] Add first-run environment doctor and toolchain diagnostics.
- [ ] Add reproducible install/update/uninstall flows with checksums and rollback.
- [ ] Publish versioned language and toolchain compatibility guidance.

## Phase 2: application engineering

- [x] Templates for a command, JSON API, web app and library (`emerald new`).
- [x] TXF components, a gallery and a `txf` template.
- [ ] Storage and deployment decisions in the templates.
- [ ] Native desktop and WebAssembly starter applications.
- [x] Dependency and file inventory reports (`emerald convert`).
- [ ] Standardized test, accessibility, performance, privacy, and security gates.
- [ ] Generated architecture decisions, test plans, release notes, and operator handoffs.

## Phase 3: conversion and modernization

- [x] Source inventory for existing applications.
- [ ] Behavior baseline for existing applications.
- [ ] Framework/runtime compatibility matrix.
- [ ] Incremental strangler migration plan and rollback points.
- [ ] API/data contract parity tests and golden workflow tests.
- [ ] Side-by-side performance and accessibility validation.
- [ ] Cutover only after explicit acceptance of parity and operational readiness.

## Phase 4: agent team runtime integrations

- [x] Claude Code plugin packaging, checked with `claude plugin validate`.
- [x] Emerald Agent: a terminal agent with approvals, standards and design reviews.
- [ ] Plugin run by an agent on a real task.
- [ ] Generic Agent Skills packaging.
- [ ] Additional adapters for supported agent runtimes.
- [ ] Agent assignment/ownership manifest and machine-readable handoff records.
- [ ] Automated evidence collection and reviewer gates.
- [ ] CI workflows for skill lint, plugin manifest validation, and example project smoke tests.

## Release gates

A release requires reproducible build/install evidence, passing compiler/package/application tests, security review of trust boundaries and dependencies, accessibility and brand checks, documented target support and known limitations, migration/rollback guidance, independent review, and explicit product acceptance.

## Current verified limitations

- The inherited language is pre-alpha and may break compatibility before 1.0.
- The inherited ownership checker has known gaps.
- Inherited cryptography and TLS are unaudited.
- The compiler, file extension and package names still use Blood. `emerald` is a front end to it.
- Only Linux x86-64 has been tested; see [the validation report](emerald/VALIDATION.md).
- Unchecked roadmap items are not represented as implemented.
