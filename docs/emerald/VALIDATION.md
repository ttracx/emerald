# Validation report

Emerald 0.1.0 with Blood 0.0.26, checked 2026-12-28 by Claude on Ubuntu, x86-64, 2 cores, Clang 18, and on a Mac with Apple silicon, macOS 27.4, Clang 21.

## Tested

| Check | Result |
|---|---|
| `blood test apps/emerald/` | 9 passed, 0 failed, 0 refused |
| `blood check` and `blood lint` on `apps/emerald` | Clean |
| Quick start step 1 in an empty home folder | Checksum accepted, `emerald doctor` ends in `ready` |
| `blood test thox/txf/ thox/gallery/` | 23 passed, 0 failed, 0 refused |
| Colour pairs in TXF Emerald, all four themes | Text at least 4.5:1; control edges, focus and main button at least 3:1; main and secondary text 7:1 in the contrast themes |
| Gallery in Chrome 159 with scripts off | Review, blocked places, settings, dialogs, Escape, focus return and theme choice work. No sideways scrolling on any screen from 320 to 1024 px |
| Gallery in forced colours | Looked at one screen; labels, edges and selection stay visible |
| `txf` project in an empty home folder | Packages download, both tests pass; the built app answers in Chrome |
| `blood test thox/agent/` | 20 passed, 0 failed, 0 refused |
| Emerald Agent in a terminal with a scripted model | Approve, refuse, undo, stop, server error, retry, paste, themes, resize and quit work. Stopping a request took under 3 seconds |
| Emerald Agent with a real local model, Qwen3 4B on llama.cpp | Read files, edited two projects after approval, ran their commands and undid both edits. In one run it claimed a change it had not made, which led to the program's own count |
| Emerald Agent with Qwen2.5 Coder 3B | Answered without calling any tool. The screen now says when that happens |
| `emerald-agent review check` against the original Quiet Precision checker | Same result on its sample review: 1 passed, 2 pending. A changed file is caught |
| On the Mac: install into an empty home folder, build both programs, `emerald doctor` | Ends in `ready` |
| On the Mac: `blood test apps/emerald/ thox/` | 52 passed, 0 failed, 0 refused |
| On the Mac: `emerald-agent ask` with Qwen2.5 14B on Ollama | Read the file and gave the right answer in 25 seconds |
| `blood test pkg/ui/tokens/`, Linux and Mac | 80 passed, 0 failed, 0 refused |
| Native TXF component example, drawn by Metal on the Mac in both themes | Looked at. It showed status chips below 4.5:1 in the dark theme and a window too short for its buttons; both are fixed |
| `emerald new` for `cli`, `api`, `web`, `lib`, then `check`, `lint`, `test` | All pass |
| `web` template built, started and used in Chrome | Page loads without script errors; the form shows the API's answer |
| `emerald convert` on a three-file TypeScript and JavaScript sample | Plan and starter project written; the starter's test passes |
| `emerald convert` on an app of about 658,000 lines | Inventory of 2,986 files and 252 dependencies in under a second. It counts vendored code, and 232 dependencies needed a person |
| 0.3.0 on Windows 11 x64 (one PC, Clang 23.1.7, Visual Studio 2022 tools), 2026-12-29: `blood test thox/agent apps/emerald` | 43 passed, 0 failed, 0 refused |
| 0.2.0 on the same PC, as the baseline | Built, but every engine verb stopped with exit 126: Windows has no way to replace a running program. A project got its whole path as its name |
| 0.3.0 on Windows: `new`, `doctor`, `check`, `lint`, `test`, `run`, `plant`, `handoff`, `agent` | Work, and exit codes come through. `plant` caught a bug and reported one the test cannot see |
| Emerald Agent's folder rule on a real Windows disk | A junction out of the folder, `..\`, other drives, `.env::$DATA`, `.env.`, `.GIT\config`, `\\?\` and short names are refused; either slash and any letter case work inside |
| Emerald Agent on Windows inside ThoxCode, Qwen2.5 14B on another computer | Answered a question, waited for approval, then changed exactly one line |
| 0.3.0 on the same Windows PC, 2026-12-30: `doctor`, `new hello`, `test`, `run -- ada` in PowerShell | Exit 0 each; one test passed, and the program printed `hello, ada` |
| Other names Windows opens a sample `.env` by, same PC, through `CreateFileW` | `.env.`, `.env` with a space after it, `.ENV`, `.env...` and `.env::$DATA` all returned its contents. The agent's rules refuse each; the short name `ENV~1` did not exist on that drive |
| Engine verbs through `emerald` | Output and exit codes come from `blood` |
| Fork colours: `pkg/ui`, `apps/bterm`, `pkg/tui`, `compiler/diag` tests | No new failures against unmodified Blood (below) |
| Engine built from this source with `--dev` | Builds in about 3 minutes and prints the green accent |
| `claude plugin validate` on the plugin and marketplace, then an install into an empty profile | Pass; six skills and three agents listed |
| `blood-dev kaizen --strict`, the repository hygiene gate | Pass |
| `blood test apps/emerald/` with `emerald plant`, 2026-12-29, Linux x86-64 | 19 passed, 0 failed, 0 refused. Ten are new: the list format, a bug that fits zero or two places, the copy, the scratch folder, and the verb from end to end on an in-memory file system with scripted checks |
| `emerald plant` on a real port: ThoxCode's theme generator, 17 listed bugs, the check being its comparison with the Rust original | `planted=17 caught=17 missed=0`, exit 0, 13 seconds |
| A list of two bugs on the same port: one no output can show (the older WCAG luminance threshold) and one of the seventeen | The first prints `MISSED`, the second `caught`, `planted=2 caught=1 missed=1`, exit 1 |
| `emerald plant` with a bug that fits nowhere, with a check that always fails, and with no arguments | Refused with exit 1, 1 and 2, each naming the cause. No scratch folder left behind |
| On an Apple silicon Mac, 2026-12-29, toolchain installed with `--root` on an external drive: `emerald doctor`, `blood test apps/emerald/ thox/`, and `emerald plant` on the same port | `ready`; 62 passed, 0 failed, 0 refused; `planted=17 caught=17 missed=0` in 23 seconds |

`pkg/ui` and `apps/bterm` together: 47 of 2,278 tests fail here, and the same 47 fail on unmodified Blood at `40b15fc`. All 47 are checks of the C window hosts for Linux, Windows and Android.

`skill_drift_tests` fails 1 of 21 here, in Blood's install snippet test, and fails the same one on unmodified Blood.

## Not tested

| Not tested | Why |
|---|---|
| Emerald Agent's screen on macOS | Only its `ask` command was run there |
| Emerald Agent with a hosted model | Only local models here. The review before anything is sent is covered by tests |
| Emerald Agent on a large project or a long session | Only small folders were tried. The test machine produced about 3 words a second |
| Emerald Agent with people | Nobody but its author has used it |
| TXF Emerald in Safari and Firefox | Only Chrome here |
| TXF Emerald with a screen reader | None here. Labels and roles are in the markup; how they sound is unknown |
| TXF Emerald with real devices or services | The gallery uses sample data and sends nothing |
| Linux arm64 | No machine here |
| `emerald plant` on a large package or with a slow check | The one real run copied a package of 14 files 18 times. It runs the bugs one after another |
| Native TXF components with a keyboard, a screen reader or reduced motion | Only still pictures were checked |
| A second port proven with this repository's tools | ThoxCode's theme generator, about 1,500 lines of Rust, was ported in its own private repository: three output files the same byte for byte, 20 tests, the comparison tested with `emerald plant`. Linux x86-64 only, and not in use there |
| A real app converted from start to finish | One part of a large app was ported, a document-search store of about 900 lines of Rust. It gave the same answers on 3,646 requests, but isn't in use |
| The skills with an agent other than their author | Not run |
| The recoloured UI on screen | No GPU desktop here. Contrast is covered by tests; appearance is not |
| Blood's website in green | It does not build with 0.0.26, because of an error in a file this fork did not change. Blood's notes ask for 0.0.23 |
| Release-mode engine build | Only `--dev` was built |
| Performance | Nothing in Emerald claims any |

Blood's TLS and cryptography are unaudited. Nothing here changes that.
