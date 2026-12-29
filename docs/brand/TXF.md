# Emerald brand system: THOX TXF 5.1

## Source of truth

Emerald follows the current normative THOX TXF 5.1 contracts. The canonical machine-readable color/font token pack currently identifies itself as TXF 5.0 (pack version 0.2.0): https://github.com/Thox-ai/thox-nicec0re-txf/blob/main/design/txf-tokens.json. Do not infer that the token-pack metadata version overrides the current normative TXF specification. The current experience standard is https://github.com/ttracx/thox-experience-fabric/blob/main/standards/txf-5-specification.md (TXF 5.1). The Quiet Precision design foundation is https://github.com/ttracx/thox-experience-fabric/blob/main/docs/txf-5/quiet-precision/Design-Foundation.md. The consolidated identity and asset catalog lives in https://github.com/ttracx/thox-brand-design-system.

Do not treat this document as an independent token source. When the canonical TXF token file changes, update this mapping and any generated Emerald theme artifacts in the same reviewed change.

## Brand lock

**Normative experience standard:** TXF 5.1. **Token pack metadata:** TXF 5.0, pack 0.2.0. The values below are retained from the current token pack; any semantic or component-level adoption must follow TXF 5.1 and its shared accessibility, interaction, information-architecture, and response-quality contracts.

- Primary brand green: #05A451.
- Dark interactive accent and focus: #37C77A.
- Light-mode action: #047C3D.
- Tagline: Your AI. Your Data. Your Rules.™
- UI typeface: Inter.
- Monospaced typeface: JetBrains Mono.
- Canonical spelling: TXF.

Retired palette values are prohibited. Do not substitute generic neon green, mint, or legacy Blood red for the TXF primary green.

## Dark expression

| Token | Value | Emerald use |
|---|---|---|
| canvas | #09090B | Application and editor background |
| surface | #18181B | Main panels and workspaces |
| elevated | #27272A | Menus, dialogs, elevated cards |
| border | #3F3F46 | Dividers and control boundaries |
| fg | #FAFAFA | Primary text |
| fg2 | #A1A1AA | Secondary text |
| primary | #05A451 | Primary actions and selected states |
| accentOnDark / focus | #37C77A | Focus rings and active emphasis |
| mesh | #60A5FA | Link accent |
| space | #919CF8 | Visited-link accent |
| hosted | #FBBF24 | Hosted/neutral status |
| danger | #F87171 | Error and destructive status |

## Light expression

| Token | Value | Emerald use |
|---|---|---|
| canvas | #FAFAFA | Application background |
| surface | #FFFFFF | Main panels |
| elevated | #F4F4F5 | Elevated controls |
| border | #E4E4E7 | Dividers and boundaries |
| fg | #09090B | Primary text |
| fg2 | #52525B | Secondary text |
| action | #047C3D | Primary action and focus |
| softGreen | #E7F6EE | Subtle positive surfaces |
| hosted | #F59E0B | Neutral/alert state |

## Application rules

1. Use semantic tokens, not hard-coded colors scattered through components.
2. Maintain contrast and visible focus states. Verify contrast for every text/control pairing before release.
3. Keep status colors semantic. Brand green does not mean success in every context.
4. Use dark and light expressions consistently. Do not create per-feature palettes.
5. Use official THOX logo assets from the brand library and preserve geometry and clear space.
6. Avoid gradients, glow, glass, or animation unless relevant TXF surface guidance explicitly supports them.
7. Keep the interface quiet, precise, legible, and information-dense without visual clutter.
8. Test reduced motion, keyboard navigation, high contrast, and screen-reader behavior.

## Components

[TXF Emerald](../../thox/txf/README.md) implements these colours, with TXF 5.1's states and wording, for web pages. It is a variant and does not amend the standard; its README lists each difference.

## Upstream asset replacement

Emerald's identity must not erase provenance. Retain upstream source assets and notices where required. Replace Blood-facing product presentation only where it is THOX-owned and does not misrepresent upstream authorship. Do not alter compiler semantics merely to change branding.

## Emerald component variant

Emerald implements a consumer-side TXF 5.1 software profile with reusable semantic tokens and components. See [the component API](./TXF-COMPONENTS.md) and [the Quiet Precision software specification](./EMERALD-TXF-QUIET-PRECISION.md). This is an Emerald implementation, not an upstream TXF amendment.

## Quiet Precision for software

Quiet Precision is applied to Emerald as a software product-experience discipline, not as a hardware styling preset. Follow the seven transferable principles in [docs/PRODUCT_EXPERIENCE.md](../PRODUCT_EXPERIENCE.md): start with a verb, let form teach use, tell the truth at the point of action, spend precision where people encounter it, give every material a reason, make recovery part of the story, and evolve appearance with evidence.

For Emerald, this means task-led navigation, visible ownership and workflow state, verifiable claims, accessible controls, explicit failure recovery, and restrained visual expression. Hardware-specific material, finish, enclosure, and fit rules do not apply to software unless a relevant product requirement independently establishes them.

The Emerald mark is a product mark, not the official THOX logo. Use official THOX identity assets only from the canonical brand library and preserve their geometry, clear space, and approved usage.
