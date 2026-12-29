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
| 2026-12-28 | TXF Emerald is a variant of TXF 5.1, not a new version of it | Colours, words and themes stay TXF's. Its rules move into types, so a screen that guesses a location or hides why a control is off doesn't compile | TXF adopts or rejects the differences |
| 2026-12-28 | Components render HTML on the server, with no JavaScript | Everything works before any script loads, and there is nothing to keep in step | A screen needs live updates |
| 2026-12-28 | Anything typed is reviewed on a page the server sends back | A dialog drawn earlier can't show text typed later | Never |
| 2026-12-28 | THOX packages live in `thox/`, not `pkg/` | Blood's tools list and publish what is in `pkg/` | THOX.ai hosts its own package catalogue |
| 2026-12-28 | `txf` projects pin one commit of this repository for three packages | The engine refuses `html` from two sources | A release tag exists to pin instead |
| 2026-12-28 | Emerald Agent is its own program, started by `emerald agent` | `emerald` builds from `std` alone in one step. The agent needs the network, a terminal and C calls | Never |
| 2026-12-28 | The agent has no `https` | Keys would travel through TLS nobody has audited. A gateway on the same machine does it safely | Blood's TLS is audited |
| 2026-12-28 | The program, not the model, says what a request changed | In a live test a model said it had changed a file and tests passed, after both its edits were refused | Never |
| 2026-12-28 | Enter alone means no, and the bright button is the one Enter presses | With "Allow" always green, the screen pointed at the wrong button | A study with people shows otherwise |
| 2026-12-28 | Quiet Precision's review method is rebuilt here, without THOX's internal review files | This repository is public and those files are not cleared for release | The owner clears a file |
| 2026-12-29 | `emerald plant` runs a check on copies with one bug each, and takes the bugs from a list | The second port, ThoxCode's theme generator, needed this and had it as a shell script with Python inside. A port's proof is its comparison, so the tool that tests the comparison belongs with `convert`, written in Emerald. The bugs are a list a person writes, not changes the tool invents: each line names a mistake someone could make in that port, and a miss can be read | The list of bugs is better made by a tool that reads the port, and its misses can still be read |
| 2026-12-29 | A bug must fit its file exactly once | A bug that lands in two places, or none, does not say which line the check failed to guard. It also makes the list fail loudly when the source moves on | Never |
| 2026-12-29 | 0.2.0 holds `plant`; no version without a release | A version is a release with programs for both tested platforms. `plant` sat on `main` under 0.1.0 until it had run on the Mac, then 0.2.0 was cut the same day | Never |
| 2026-12-29 | On Windows, a name that could open another file than it spells is refused, even where it would be harmless | Streams, devices, short names and dropped dots each open a way around the rules for secrets and `.git` | When std can give the final name of a file |
| 2026-12-29 | 0.3.0 adds Windows x64 | It ran there, on one PC. Blood still calls Windows experimental, and so does Emerald | Never |

## Assumptions

- "A variant of TXF in it" means a component package written in Emerald that apps can depend on, with a gallery to see it.
- "TXF branding" means TXF 5 tokens, read from `ttracx/thox-experience-fabric` at `cc99279` and matching `docs/brand/TXF.md`.
- The name Emerald has not been checked for trademark conflicts.
