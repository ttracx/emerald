# Decision log

| Date | Decision | Why | Reverse it when |
|---|---|---|---|
| 2026-12-28 | Rename the product, not the language: `.blood` files, `package.blood` and `BLOOD_*` stay | The compiler is written in itself. Blood's released binaries must be able to build this source, and `http`, `sql` and other packages are fetched from Blood by version. Renaming about 4,400 files would break both and end easy merges | THOX.ai decides to stop following upstream and host its own compiler releases |
| 2026-12-28 | `emerald` is a separate program that starts `blood` | It adds verbs without touching the compiler's command line, which its own tests pin | Blood gains a plug-in system for verbs |
| 2026-12-28 | `#05A451` is the accent, not `#10B981` | TXF 5 tokens and the design system lock name `#05A451` as the only brand green | TXF changes |
| 2026-12-28 | Dark theme: near-black label on `#05A451`. Light theme: white on `#047C3D` | White on `#05A451` is 3.3:1 and fails the kit's own contrast tests. Both pairs are TXF tokens | TXF changes |
| 2026-12-28 | Red stays for errors, deletions and destructive buttons | It is a warning, not branding | Never |
| 2026-12-28 | `convert` plans and does not translate | A translation nobody checked is worse than none. The skill makes an agent prove each file against the original | A checked translator exists for one language |
| 2026-12-28 | `emerald handoff` fails on an untouched starter file | A template that passes its own check would let empty handoffs through | Never |
| 2026-12-28 | Blood's website is recoloured but not deployed | It describes Anomaly's product under Anomaly's name | Emerald needs its own site, written from scratch |
| 2026-12-28 | One plugin, `emerald-engineering`, from two lanes | Two lanes each built a plugin with a skill named `emerald`. PR #2's was already merged, so its names stay and the tested instructions moved into it | Never |
| 2026-12-28 | Blood's README stays below Emerald's | PR #2 kept it, and one of Blood's own tests reads it | Emerald stops following upstream |
| 2026-12-28 | MIT for THOX.ai's additions, marks reserved | It matches the fork's licence, so code can move either way | Legal advice says otherwise |

## Assumptions

- "TXF branding" means TXF 5 tokens, read from `ttracx/thox-experience-fabric` at `cc99279` and matching `docs/brand/TXF.md`.
- The name Emerald has not been checked for trademark conflicts.
