# Emerald product experience

**Standard:** THOX Experience Fabric (TXF) 5.1  
**Design discipline:** Quiet Precision  
**Applies to:** Emerald documentation, developer workflows, plugin interactions, CLI presentation, and future application surfaces.

## Product promise

Emerald helps people move from an application goal to a dependable implementation without losing control of their code, data, decisions, or team. Its interface and documentation should make the next useful action obvious and the current state trustworthy.

**THOX principle:** Your AI. Your Data. Your Rules.™

## The moment of use

A developer opens Emerald with a concrete outcome in mind. They need to discover the first action, choose whether to create or convert an application, understand what Emerald and its agents are doing, verify the result, and resume later without repeating discovery.

Every README, skill, command, and future UI surface should support that journey.

## Quiet Precision applied to software

Quiet Precision is a product-experience discipline. Hardware-specific rules such as enclosure geometry, material finish, and physical fit are not copied into software. The transferable principles are applied to information architecture, interaction, state, recovery, and visual expression.

| Principle | Emerald application |
|---|---|
| **Start with a verb** | Lead with actions such as Create, Convert, Resume, Verify, and Release. Avoid abstract feature names when a task verb is clearer. |
| **Let form teach use** | Make the primary route and expected next step visible. Use progressive disclosure for advanced configuration rather than hiding core actions. |
| **Tell the truth at the point of action** | Show the real owner, branch, commit, tool result, and current status. Never imply that an agent is running, a test passed, or a deployment succeeded without evidence. |
| **Spend precision where people encounter it** | Prioritize first-run setup, project selection, agent assignment, error recovery, and release gates. Keep low-value decoration quiet. |
| **Give every material a reason** | Every color, label, icon, panel, and status indicator must improve recognition, hierarchy, or action. Remove ornamental UI that adds no task value. |
| **Make recovery part of the story** | Preserve work and context through failed builds, missing dependencies, agent blockers, conflicting changes, stale handoffs, and failed parity checks. Explain the cause and next safe action. |
| **Evolve appearance with evidence** | Change the interface only when an observed task, accessibility need, or validated product requirement supports the change. Record the reason and a revert condition. |

## Focus, Tension, Purpose

Use these three lenses when reviewing a workflow or proposing a change.

- **Focus:** What is the first action? What cue helps the person find it without coaching?
- **Tension:** Which needs compete? Examples include speed versus informed control, concise status versus sufficient evidence, and parallel execution versus clear ownership.
- **Purpose:** If one element is removed, what task, state distinction, recovery path, or recognition cue becomes harder?

A proposed change should improve the user outcome without hiding important state or increasing avoidable effort.

## Workflow and state language

Use one vocabulary across the README, skills, agent reports, and handoff records.

| State | Meaning | Minimum evidence |
|---|---|---|
| **Discovered** | The repository, environment, constraints, and baseline have been inspected. | Source paths, environment facts, known unknowns |
| **Planned** | Scope, interfaces, owner, and acceptance criteria are defined. | Plan or decision record |
| **Delegated** | A bounded assignment has been issued. | Owner, branch/worktree, scope, return contract |
| **Implemented** | A change exists in a named commit. | Commit SHA and changed paths |
| **Verified** | Required checks have been run and passed. | Exact commands, environment, results, evidence |
| **Blocked** | Work cannot safely proceed. | Cause, impact, evidence, next owner/action |
| **Accepted** | The authorized product owner confirms the acceptance criteria. | Explicit acceptance record |

Do not collapse these states into “done.” Review, merge, deployment, and acceptance remain distinct events and must be reported separately.

## Recovery requirements

Every material workflow must explain:

1. What happened and what is known.
2. What did not happen or remains unverified.
3. Whether user work or state is preserved.
4. Who owns the next action.
5. The safest available recovery or retry path.
6. What evidence will show recovery succeeded.

Do not erase failed attempts from the record. Do not silently retry destructive actions, migrate production data, publish, merge, or change live routing without the required authorization.

## Visual and interaction expression

Use the canonical tokens referenced in [TXF brand mapping](brand/TXF.md) and the [Emerald component profile](brand/EMERALD-TXF-QUIET-PRECISION.md). Do not invent a parallel Emerald palette.

For web pages, use [TXF Emerald](../thox/txf/README.md). For native windows, reusable components live in `pkg/ui/kit/txf.blood` and semantic token roles in `pkg/ui/tokens/txf.blood`. The current primitives cover verb-led actions, explicit workflow status, quiet surfaces, callouts, separators, and recovery panels. Use the [component API reference](brand/TXF-COMPONENTS.md) rather than reimplementing those patterns in product screens.

- Keep surfaces neutral and readable. Use Emerald green for primary actions and selected states, not as a universal success color.
- Use semantic status colors only for their defined meaning. Pair color with text, iconography, or shape so state is not color-only.
- Maintain visible keyboard focus, logical focus order, accessible names, sufficient contrast, responsive behavior, and reduced-motion support. Focus, hover, pressed and disabled states must remain distinct and keyboard reachable.
- Prefer clear typography, disciplined spacing, and consistent component behavior over gradients, glow, glass, or decorative animation.
- Use approved THOX brand assets without distortion. The Emerald product mark must not be presented as the official THOX logo.

## Documentation requirements

Each major workflow guide should state:

- Who the workflow serves and the user outcome.
- The first action and required prerequisites.
- What Emerald actually does and what remains the user's responsibility.
- Supported platforms and known limitations.
- Expected success, failure, and recovery states.
- Security, privacy, data ownership, and permission boundaries.
- Exact verification steps and what evidence is produced.
- The next owner or handoff when work is delegated.

Use examples that work with the current toolchain. Mark planned features as planned. Never describe a roadmap item as an existing capability.

## Review method

`emerald-agent review` keeps the record these steps need, and the `emerald-design-review` skill walks through them.

For each significant documentation or product change:

1. Pin the source revision and relevant TXF authority.
2. Name one observable user task.
3. Record the baseline and the competing needs.
4. Propose the smallest reversible improvement.
5. Inspect the actual document, command, or rendered UI.
6. Test one ordinary path and one interruption/recovery path.
7. Classify evidence as AUTHORED, CALCULATED, SIMULATED, or MEASURED.
8. Record the decision, limitation, owner, and next test.

A source critique is not a user study. A simulated walkthrough is not measured user behavior. A visual mockup is not a functioning interface. Keep these distinctions explicit.

## Authority and related records

- Normative TXF 5.1 specification: https://github.com/ttracx/thox-experience-fabric/blob/main/standards/txf-5-specification.md
- Quiet Precision design foundation: https://github.com/ttracx/thox-experience-fabric/blob/main/docs/txf-5/quiet-precision/Design-Foundation.md
- Canonical token pack: https://github.com/Thox-ai/thox-nicec0re-txf/blob/main/design/txf-tokens.json
- Canonical THOX identity library: https://github.com/ttracx/thox-brand-design-system
- Emerald brand mapping: [docs/brand/TXF.md](brand/TXF.md)
- Quiet Precision review record: [decision.md](reviews/quiet-precision/decision.md)
- First-run and recovery study protocol: [first-run-study.md](reviews/quiet-precision/first-run-study.md)

TXF authority is controlled upstream. This document applies the current principles to Emerald and does not independently amend TXF.
