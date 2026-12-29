# Emerald project handoff

**Status:** THOX identity, product-experience documentation, and agent-engineering foundation committed on feature branch; PR #2 is draft and unmerged.  
**Repository:** ttracx/emerald  
**Default branch:** dev  
**Working branch:** feat/txf-agent-engineering  
**Upstream:** anomalyco/blood  
**Normative experience standard:** THOX TXF 5.1
**Canonical token-pack metadata:** TXF 5.0, pack 0.2.0

## Purpose

Emerald is the THOX-branded evolution of the Blood language fork. It retains the upstream compiler foundation and adds a TXF-native developer experience, application creation/conversion workflows, and a disciplined agent-team operating model.

## Verified baseline

- Public repository and fork relationship verified.
- Repository defaults to dev.
- Upstream README describes Blood as pre-alpha with breaking changes before 1.0.
- Upstream AGENTS requires the Blood skill, style guide, and architecture invariants before compiler/language work.
- Existing CLI and package identity still use blood; Emerald CLI rename is not implemented.
- Upstream MIT license and notices must be preserved.
- Current normative experience standard is TXF 5.1 (thox-experience-fabric/standards/txf-5-specification.md, inspected SHA 8e33b6901d00abda91b85ed25c70b5762592651b).
- Quiet Precision foundation is R02, 1 December 2026 (inspected SHA 6205a357ddee0b76ab9acb976e8f6a1ed549cd6d).
- Canonical token pack remains metadata-labeled TXF 5.0, pack 0.2.0 (inspected SHA e9fa1158781240a3f2b6ee26d32e266a9992292a); do not confuse token-pack metadata with the normative TXF 5.1 standard.
- Primary green is #05A451; dark accent/focus is #37C77A; light action is #047C3D.
- Canonical TXF token source: Thox-ai/thox-nicec0re-txf/design/txf-tokens.json.
- Canonical brand library: ttracx/thox-brand-design-system.

## Workstream ownership

| Workstream | Owner | Status | Output |
|---|---|---|---|
| Fork identity / TXF mapping | Lead integrator | Implemented in feature branch | THOX README, TXF 5.1 mapping, Emerald product mark |
| Plugin packaging | Agent tooling engineer | In progress | Claude Code plugin manifest and skills |
| App creation workflow | Application architect | In progress | emerald-create-app skill |
| App conversion workflow | Migration architect | In progress | emerald-convert-app skill |
| Team handoff protocol | Lead / quality engineer | Implemented in feature branch | emerald-team-handoff skill and this file |
| CLI rename | Compiler/tooling owner | Not started | ADR, implementation, compatibility tests |
| Full UI rebrand | UI/TXF owner | Not started | TXF tokens and approved assets applied to remaining Emerald-owned UI surfaces |
| Local toolchain setup | Workstation owner | Blocked | Requires approved workstation access and environment inspection |

## Repository rules

- Follow AGENTS.md, skills/blood/SKILL.md, docs/style.md, and docs/invariants.md for Blood code/compiler changes.
- Do not introduce new shell/Python tooling where the Blood contribution rules prohibit it. Keep CI YAML thin.
- Do not add duplicate helpers or caches; extend the canonical owner or stop and document the gap.
- Do not claim production security from the inherited ownership checker, TLS, or cryptography.
- Keep upstream attribution and third-party notices intact.
- Use canonical TXF tokens and approved THOX marks.
- Public publishing and releases remain subject to THOX governance and required approvals.

## Agent operating contract

Lead/integrator owns scope, shared contracts, integration, and acceptance. Specialists receive isolated worktrees/branches and explicit file ownership. No concurrent edits to shared paths. Every agent returns commit IDs, changed paths, exact commands/results, security findings, known gaps, blockers, and next actions. Full schema is in plugins/emerald-engineering/skills/emerald-team-handoff/SKILL.md.

## Validation status

- GitHub repository metadata and existing root files inspected.
- TXF token values cross-checked against canonical machine-readable source.
- Plugin manifest and skill workflows authored in the feature branch.
- Root README, plugin README, roadmap, TXF mapping, lead skill, and this product-experience record updated to THOX TXF 5.1 and Quiet Precision.
- PR #2 is open as draft, targeting dev; it has not been merged.
- Compiler installation, plugin runtime loading, CI, and application smoke tests: not run.
- Workstation policy/setup endpoint was unavailable during this session; no local installation is claimed.

## Next actions

1. Review feature branch diff and ensure upstream files were not overwritten accidentally.
2. Validate the README task-led entry route against the plugin manifest and skill frontmatter.
3. Validate Claude Code plugin with a compatible runtime.
3. Add CI checks for plugin manifest and skill frontmatter.
4. Apply approved THOX identity assets and canonical TXF theme tokens to remaining Emerald-owned assets and site/editor surfaces.
5. Design CLI rename with explicit compatibility and migration plan.
6. Set up and verify local compiler/toolchain once workstation access is available.
7. Keep this handoff updated with exact commits, test evidence, and blockers.

## Quiet Precision Studio review

- Product experience requirements: docs/PRODUCT_EXPERIENCE.md (AUTHORED software application of transferable Quiet Precision principles; hardware-specific rules excluded).
- Review: docs/reviews/quiet-precision/decision.md (AUTHORED critique, source inspection only; current TXF 5.1 and R02 Quiet Precision sources pinned).
- Proposed study: docs/reviews/quiet-precision/first-run-study.md (AUTHORED protocol; no participant evidence).
- Review focus: first-run entry action, create/convert/resume routing, truthful agent state, blocked-work recovery, and durable ownership.
- Recommendation: make /emerald the primary task-led entry point; keep Blood as the actual compiler CLI until a tested rename; use neutral TXF surfaces and Emerald green for primary action/selection rather than blanket success.
- Team assignment state: role briefs are conceptually identified from the Quiet Precision roster; no authenticated dispatch or independent runtime contribution is claimed. Sadie retains integration/decision ownership; Harlan is the proposed integrated experience draft owner; Julian the companion/web lane; Clara the expression lane; Nora independent QA; Samuel documentation only after evidence is reviewed.
- Verification boundary: source text was inspected on GitHub. No local runtime, visual interface, participant session, or independent QA run occurred. The workstation policy service returned unavailable/429. Do not claim a passing review or user-tested outcome.
- Next actions: (1) inspect actual Emerald UI surfaces/screenshots; (2) prepare bounded lane briefs and dispatch through verified agent runtimes; (3) run first-use and recovery tasks; (4) revise one small reversible UI/IA slice; (5) independently verify and update this handoff with actual evidence.
