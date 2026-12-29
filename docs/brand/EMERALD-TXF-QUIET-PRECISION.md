# Emerald TXF 5.1 software component system

**Status:** Emerald consumer-side implementation proposal, revision 0.1.0.  
**Authority:** THOX TXF 5.1 remains normative. This document does not amend or supersede upstream TXF.

## Purpose

This package gives Emerald reusable UI primitives and a software-specific TXF expression. It translates Quiet Precision into observable interaction behavior, not a hardware styling preset.

## Source of truth

- Normative experience contract: [THOX TXF 5.1](https://github.com/ttracx/thox-experience-fabric/blob/main/standards/txf-5-specification.md).
- Quiet Precision foundation: [Design Foundation](https://github.com/ttracx/thox-experience-fabric/blob/main/docs/txf-5/quiet-precision/Design-Foundation.md).
- Canonical color/font pack: [thox-nicec0re-txf](https://github.com/Thox-ai/thox-nicec0re-txf/blob/main/design/txf-tokens.json).
- Emerald mapping: [TXF brand mapping](./TXF.md).

The local module is a versioned consumer profile. Canonical token changes must be reconciled with this module and its tests. Do not claim that this local variant is an independently released TXF version.

## Reusable components

| Component | Use | Quiet Precision contract |
|---|---|---|
| txf_button | Primary, secondary, quiet, destructive action | Start with a verb; one clear primary action; disabled state is non-interactive |
| txf_status_badge | Compact workflow state | State is named in text; color is never the only signal |
| txf_card | Group related work | Surfaces have hierarchy without ornamental elevation |
| txf_callout | Actionable status or recovery message | State the condition and the next step honestly |
| txf_recovery | Failure and recovery summary | State what happened, what remains preserved, and the next safe action |
| txf_divider | Separate related content | Use only where grouping improves scan and comprehension |

All components accept a theme and semantic roles. Product code should not hard-code palette values or recreate these primitives.

## Token roles

- Canvas: #09090B dark, #FAFAFA light.
- Base surface: #18181B dark, #FFFFFF light.
- Elevated surface: #27272A dark, #F4F4F5 light.
- Primary text: #FAFAFA dark, #09090B light.
- Secondary text: #A1A1AA dark, #52525B light.
- Brand fill: #05A451 dark, #047C3D light. Focus accent: #37C77A dark, #047C3D light.
- Link, visited, warning, danger, info, success, MagStack and hosted states have separate semantic roles.

Status chips, callouts, the recovery panel and destructive buttons fill with `ui.tokens.txf.tint`, an opaque mix with the base surface. A translucent fill of the same strength left small text below 4.5:1 in the dark theme.

Brand green is not a universal success color. Warning, error, blocked, and destructive states retain their own meanings.

## Seven Quiet Precision principles in software

1. **Start with a verb.** Buttons and primary actions name the operation and expected result.
2. **Let form teach use.** Grouping, labels, hierarchy and affordances make the next action discoverable without instruction.
3. **Tell the truth at point of action.** A badge or callout describes observed state, not an inferred or optimistic state.
4. **Spend precision where people encounter it.** Keyboard focus, hit targets, status, destructive confirmation and recovery receive deliberate treatment.
5. **Give every material a reason.** Surface, border, elevation and motion each serve hierarchy or feedback. Remove ornamental layers.
6. **Make recovery part of the story.** Errors identify what failed, what remains safe, and a concrete retry or return path.
7. **Evolve appearance with evidence.** A token or component change needs a task, baseline, alternative, observed outcome and retirement condition.

## Interaction and accessibility

- Text status accompanies color.
- Destructive actions use explicit destructive semantics and must not masquerade as primary actions.
- Focus is visible and keyboard reachable.
- Disabled controls do not dispatch messages.
- Reduced-motion behavior is the default for status feedback; never blink to communicate ordinary state.
- Verify WCAG contrast for every supported text/control pairing, keyboard navigation, screen-reader naming, high contrast and reduced motion before release.
- Do not use glow, glass, gratuitous gradients, or motion as a substitute for hierarchy.

## State and recovery

Use the product state vocabulary defined in docs/PRODUCT_EXPERIENCE.md: Discovered, Planned, Delegated, Implemented, Verified, Blocked and Accepted. Only show a state when its evidence exists. A recovery message must tell the user what happened, what did not happen, what remains preserved, and the next safe action.

## Evidence and adoption

The module and showcase are AUTHORED. Token contrast assertions are CALCULATED by tests when executed. No user study, accessibility audit, native runtime validation or cross-product adoption is claimed. The current package is a proposed Emerald implementation. Promotion into upstream TXF requires cross-product evidence and the normal TXF owner/compiler process.
