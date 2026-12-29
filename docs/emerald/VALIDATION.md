# Validation report

Emerald 0.1.0 with Blood 0.0.26, checked 2026-12-28 by Claude on Ubuntu, x86-64, 2 cores, Clang 18.

## Tested

| Check | Result |
|---|---|
| `blood test apps/emerald/` | 9 passed, 0 failed, 0 refused |
| `blood check` and `blood lint` on `apps/emerald` | Clean |
| Quick start step 1 in an empty home folder | Checksum accepted, `emerald doctor` ends in `ready` |
| `blood test thox/` | 23 passed, 0 failed, 0 refused |
| Colour pairs in TXF Emerald, all four themes | Text at least 4.5:1; control edges, focus and main button at least 3:1; main and secondary text 7:1 in the contrast themes |
| Gallery in Chrome 159 with scripts off | Review, blocked places, settings, dialogs, Escape, focus return and theme choice work. No sideways scrolling on any screen from 320 to 1024 px |
| Gallery in forced colours | Looked at one screen; labels, edges and selection stay visible |
| `txf` project in an empty home folder | Packages download, both tests pass; the built app answers in Chrome |
| `emerald new` for `cli`, `api`, `web`, `lib`, then `check`, `lint`, `test` | All pass |
| `web` template built, started and used in Chrome | Page loads without script errors; the form shows the API's answer |
| `emerald convert` on a three-file TypeScript and JavaScript sample | Plan and starter project written; the starter's test passes |
| Engine verbs through `emerald` | Output and exit codes come from `blood` |
| Fork colours: `pkg/ui`, `apps/bterm`, `pkg/tui`, `compiler/diag` tests | No new failures against unmodified Blood (below) |
| Engine built from this source with `--dev` | Builds in about 3 minutes and prints the green accent |
| `claude plugin validate` on the plugin and marketplace, then an install into an empty profile | Pass; four skills and two agents listed |
| `blood-dev kaizen --strict`, the repository hygiene gate | Pass |

`pkg/ui` and `apps/bterm` together: 47 of 2,278 tests fail here, and the same 47 fail on unmodified Blood at `40b15fc`. All 47 are checks of the C window hosts for Linux, Windows and Android.

`skill_drift_tests` fails 1 of 21 here, in Blood's install snippet test, and fails the same one on unmodified Blood.

## Not tested

| Not tested | Why |
|---|---|
| TXF Emerald in Safari and Firefox | Only Chrome here |
| TXF Emerald with a screen reader | None here. Labels and roles are in the markup; how they sound is unknown |
| TXF Emerald with real devices or services | The gallery uses sample data and sends nothing |
| macOS, Linux arm64, Windows | No machine here |
| A real app converted from start to finish | None chosen yet. The workflow in the skill is unproven |
| The skills with an agent other than their author | Not run |
| The recoloured UI on screen | No GPU desktop here. Contrast is covered by tests; appearance is not |
| Blood's website in green | It does not build with 0.0.26, because of an error in a file this fork did not change. Blood's notes ask for 0.0.23 |
| Release-mode engine build | Only `--dev` was built |
| Performance | Nothing in Emerald claims any |

Blood's TLS and cryptography are unaudited. Nothing here changes that.
