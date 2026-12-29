# Emerald Quiet Precision review

**Review type:** Software experience critique and study brief  
**Product:** Emerald developer experience and engineering plugin  
**Scope:** Repository entry, plugin discovery, first application workflow, agent handoff  
**Source:** feat/txf-agent-engineering; inspected repository README blob SHA 9ae4f4a1f5e6d2ed6a0cce68f374ab97a100e819, AGENTS blob SHA 9a3916ba1dccee23a9acedde381318e679075f35, Emerald plugin README blob SHA 5746ecd516144e13da4c7a3f8b5b4535e6a8343a, lead skill blob SHA e937ade4ee079c3ee148c5ae9f1d115e9aa6c96f. These are file pins, not a controlling commit or release tag.
**Evidence class:** AUTHORED critique based on source inspection. No live UI, interactive prototype, user observation, or independent runtime agent review was performed.

## Observable moment

A developer opens Emerald for the first time, identifies the correct starting action, creates or converts an app, and can resume the work through a clearly owned agent handoff without rereading the repository.

## Focus

**Current first-action cue:** The README introduces Emerald, then points to the plugin directory and four skills. The user must already understand the distinction between the root compiler, app creation, conversion, and team handoff.

**Finding:** The information architecture is technically organized but not yet task-led. The most important first action is not explicit enough. A developer should not need to infer whether to start with blood new, /emerald, or a specialist skill.

**Direction:** Present one primary start path: install/verify the supported toolchain, open the project, invoke /emerald, and let the lead skill route to create, convert, or other workflows. Keep direct specialist invocations available as secondary paths.

## Tension

The experience must preserve upstream Blood semantics and contribution constraints while giving Emerald a coherent THOX identity. A second tension is agent flexibility versus predictable ownership.

**Finding:** The docs correctly retain Blood CLI identity and pre-alpha warnings. The plugin's skill routing and handoff contract are useful, but the master skill does not yet define a fully inspectable user-facing workflow state model. Users need to see what is discovered, planned, delegated, implemented, verified, blocked, and accepted.

**Direction:** Keep blood as the actual compiler command until a tested rename exists. Brand the orchestration layer Emerald. Show the user a compact project status and named next owner, with links to durable artifacts. Do not imply synthetic role names are authenticated runtime agents.

## Purpose

**Removal test:** If the four separate skill names were removed from the first-run path, would a new developer still know how to begin and recover?

**Finding:** The current skill set is a good foundation, but the repository lacks a concise first-run task map, a common progress vocabulary, and a clear resume-this-work path from the handoff record.

**Direction:** Make the root Emerald skill the default entry point. It should create or update a durable handoff, route only when needed, and return a single next action. Each specialist skill should return the same structured evidence contract.

## Controlled TXF sources checked

- Normative specification: TXF 5.1, current file SHA `8e33b6901d00abda91b85ed25c70b5762592651b` in `ttracx/thox-experience-fabric/standards/txf-5-specification.md`.
- Quiet Precision foundation: R02, 1 December 2026, file SHA `6205a357ddee0b76ab9acb976e8f6a1ed549cd6d`.
- Canonical token pack: `design/txf-tokens.json`, file SHA `e9fa1158781240a3f2b6ee26d32e266a9992292a`; its embedded `designSystem` metadata remains `TXF 5.0`. This is explicitly distinct from the normative TXF 5.1 experience standard.
- The recommendation applies the seven review principles and restraint/recovery expectations to Emerald's software experience. No device-specific hardware token or finish claim is transferred to software.

## Quiet Precision principles applied

1. **Start with a verb:** Create an app, Convert an app, and Resume a project should be the first task choices.
2. **Let form teach use:** One obvious entry point, specialist routes as secondary affordances.
3. **Tell the truth at the point of action:** Explicitly distinguish authored, delegated, implemented, tested, reviewed, merged, deployed, and accepted.
4. **Spend precision where people encounter it:** First-run setup, toolchain failure, agent ownership, and resume are the high-friction edges.
5. **Give every detail a reason:** Avoid decorative brand treatments that compete with task hierarchy. Emerald green is an action/identity cue, not a blanket success indicator.
6. **Make recovery part of the story:** Every blocked task should show cause, evidence, owner, and a concrete resume action.
7. **Evolve appearance with evidence:** Compare actual user task performance before adopting broad UI or interaction changes.

## Recommendation

Adopt a task-led Emerald entry flow and a shared project state/handoff model before investing in elaborate UI styling. Preserve TXF restraint: neutral workspace, Emerald green for primary action and selected state, clear secondary text, semantic warning/error states, visible focus, and no decorative glow or red-heavy legacy identity.

Do not treat this critique as a completed user study or UI acceptance. The repository was inspected as source text only. The workstation policy endpoint returned an unavailable/429 response, so no local clone, plugin runtime, or visual UI was available for this review.

## Review status

- Source inspection: complete for the files listed above.
- Design critique: authored.
- Specialist assignment briefs: to be prepared by the team handoff.
- Actual independent QA/runtime dispatch: not performed.
- Participant testing: pending.
- UI implementation: not authorized by this critique.
- TXF amendment: not proposed; these are Emerald-specific experience recommendations.