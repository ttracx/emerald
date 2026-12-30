# Agent handoff: Emerald

Last verified: 2026-12-30 by Claude
Policy: THOX-REPO-001 v1.0

## Status

- Done: `emerald` 0.1.0 (new, convert, handoff, doctor), TXF colours in the UI kit, terminal tokens and engine output, logo and icons, one plugin with four skills and two agents, docs. The workstreams of PR #2 (brand mapping, product experience, plugin) are merged into this
- Done: TXF Emerald in `thox/txf` (components, four themes, page audit), the gallery, and the `txf` template
- Done: Emerald Agent in `thox/agent`, with standards, approvals and design reviews; `emerald agent`; two more skills and a design reviewer in plugin 0.4.0
- Done: TXF components for native windows in `pkg/ui/kit/txf.blood`, merged from pull request #3 after a look on a Mac and a contrast fix
- Done: 0.1.0 developer release, tag `emerald-v0.1.0`, programs for Linux x86-64 and Apple silicon Macs, announced at https://thox.ai/news/emerald
- In progress: nothing
- Done: first real port, one part of a private THOX app, proven beside its original and not in use
- Done: second real port, the theme generator of ThoxCode (private), proven byte for byte beside its Rust original on Linux x86-64 and not in use. It lives in that repository, not here
- Done: `emerald plant`, which plants listed bugs in copies of a package and reports each one a check lets through
- Done: 0.2.0 developer release, tag `emerald-v0.2.0`, with `emerald plant`, after it ran on Linux x86-64 and on an Apple silicon Mac
- Done: 0.3.0 developer release, tag `emerald-v0.3.0`: Windows x64, tested on one Windows 11 PC and inside ThoxCode there
- Done: 0.3.0 announced at https://thox.ai/news/emerald#windows. That page's version, commands and limits live in `src/content/emerald.ts` of the website repository; change them with each release
- Next: the first item in `docs/emerald/QUEUE.md`

## Key files

| Path | Role |
|---|---|
| `apps/emerald/main.blood` | Verb dispatch and the hand-over to the engine |
| `apps/emerald/convert.blood` | Dependency map and port plan |
| `apps/emerald/plant.blood` | `emerald plant`: the list of bugs, the copies, the verdicts |
| `apps/emerald/templates.blood` | What `emerald new` writes |
| `apps/emerald/emerald_tests.blood` | Tests for all of it |
| `thox/txf/README.md` | Components, how they differ from TXF 5.1, what the app must still do |
| `thox/txf/state.blood` | The states a screen can show; start here to change a rule |
| `thox/txf/sheet.blood` | Styles |
| `thox/txf/theme.blood` | The four colour sets |
| `thox/agent/README.md` | Emerald Agent: use, limits and which file holds what |
| `thox/agent/session.blood` | The conversation as a state machine; start here to change behaviour |
| `thox/agent/standards.blood` | The 16 rules and the checker |
| `thox/gallery/pages.blood` | Every component in use, and four screen patterns to copy |
| `plugins/emerald-engineering/skills/emerald/SKILL.md` | Where an agent starts writing Emerald |
| `pkg/ui/view.blood` | UI accent, `Theme.dark` and `Theme.light` |
| `pkg/ui/tokens/theme.blood` | Terminal accent |
| `compiler/diag/render/human.blood` | Engine output colours |
| `docs/brand/TXF.md` | Colour and mark rules, with their TXF sources |
| `docs/PRODUCT_EXPERIENCE.md` | Quiet Precision requirements for anything a person sees |
| `pkg/ui/tokens/txf.blood` | Emerald-owned TXF 5.1 semantic color profile, independent of the UI runtime |
| `pkg/ui/kit/txf.blood` | Reusable action, status, surface, callout, divider and recovery components |
| `pkg/ui/tokens/txf_tests.blood` | Calculated contrast and semantic-separation regression tests |
| `pkg/ui/examples/txf_quiet_precision.blood` | Runnable component showcase (drawn on a Mac; keyboard and screen reader untested) |
| `docs/brand/EMERALD-TXF-QUIET-PRECISION.md` | Software-specific TXF variant and Quiet Precision component contract |
| `docs/brand/TXF-COMPONENTS.md` | Component API quick reference |
| `docs/DEVELOPMENT.md` | Architecture, changed upstream files, sync steps |
| `docs/emerald/DECISIONS.md` | Why things are the way they are |
| `docs/emerald/QUEUE.md` | Ordered work after Next |

## Conventions

- Naming: `Emerald` in prose, `emerald` for the command. Source files stay `.blood`
- Commit style: `emerald: what changed`, straight to `main`, no pull request. `dev` stops at `5ccce0a`; do not commit there
- Release: bump the version in `apps/emerald/main.blood` and `thox/agent`, build with `BLOOD_CPU=generic` on x86-64, tag `emerald-v<version>`. Plain `v*` tags are Blood's
- Checks run locally. Do not add or rely on GitHub Actions
- Test: `blood test apps/emerald/ thox/`
- Build the agent: `blood build agent.main -o "$HOME/.blood/bin/emerald-agent"`. Check its screen in a real terminal or tmux; `pyte` lacks scroll commands and shows false gaps
- Run `emerald-agent lint` on changed files
- After changing `thox/txf`: push, move `TXF_COMMIT` in `templates.blood`, then test a new `txf` project
- Markup spliced into a `<select>` is dropped without an error by `pkg/html`. Write options through its buffer, as `choice_field` does
- Finish: `blood check apps/emerald && blood lint apps/emerald && emerald handoff .`
- Build: `blood build emerald.main -o "$HOME/.blood/bin/emerald"`
- For Blood code and the compiler, follow `AGENTS.md`, `skills/blood/SKILL.md`, `docs/style.md` and `docs/invariants.md`
- One lane per file at a time, each on its own branch or worktree. The lead integrates
- Never edit upstream files for style. Every changed line is a future merge conflict

## Blockers and open questions

- Emerald Agent has only been used by its author, with small local models
- THOX's internal Quiet Precision review files are not in this public repository. Do not add them without the owner's word
- TXF Emerald is untested in Safari, Firefox and with a screen reader
- The release has no Linux arm64 programs; only the three tested platforms are included
- Linux arm64 is untested. Whoever has the machine can run the quick start. On Windows only the `cli` template was tried; the web templates were not
- The Mac programs are not signed or notarised
- `docs/assets/ui.png` still shows the red UI. A new capture needs a Mac or a Linux desktop with Vulkan
- TXF 5.1 is the standard; its token file still calls itself TXF 5.0, pack 0.2.0. Not a conflict, do not "fix" it
- Open pull request #1 is ImgBot's image compression. It touches icons this work replaced; close it or let it rebase
- The Quiet Precision review and first-run study are written from source reading. No participant has been tested
- The name Emerald has had no trademark check

## Assignments

An assignment is a request, not proof that anyone ran it.

| Lane | Task | Inputs | Exit evidence | Stop |
|---|---|---|---|---|
| Claude | Port the next part of the app in the queue | The part Tommy names, `emerald-convert-app` skill | Commit, fixtures matched out of total | A `review` dependency has no answer |
| Codex | Sync `main` with Blood upstream | `docs/DEVELOPMENT.md` sync steps | Base and head commit, `blood test apps/emerald/` output | A conflict outside the listed files |
| Hermes | Run the quick start on Linux arm64 | `docs/QUICKSTART.md` | `emerald doctor` output ending in `ready`, system version | The installer refuses the checksum |
| Hermes | Use Emerald Agent on one real task with a model of 14B or more | `thox/agent/README.md` | The task, the model, what it changed, and each place it misled | It asks to run something outside the folder |
| Codex | Check the gallery in Safari and Firefox with VoiceOver | `blood run gallery.main`, `thox/txf/README.md` | Browser versions, a result per screen, a fix commit for each fault | A fix would change a TXF colour or word |
| Muse | Draft a short post on what Emerald is | `README.md` | Draft text, not published | A claim the README does not make |
| DigitalHumans | Check brand green, logo and wording | `docs/assets/emerald-dark.svg`, `docs/previews/` | Findings list | A change to THOX.ai marks is needed |

## Evidence

| Command | Result |
|---|---|
| `blood test apps/emerald/` | 19 passed, 0 failed, 0 refused |
| `emerald plant` on ThoxCode's theme port, 17 listed bugs | `planted=17 caught=17 missed=0`, on Linux x86-64 and on an Apple silicon Mac |
| `blood test apps/emerald/ thox/` on an Apple silicon Mac, 2026-12-29 | 62 passed, 0 failed, 0 refused |
| `blood test thox/agent/` | 20 passed, 0 failed, 0 refused |
| `blood test thox/txf/ thox/gallery/` | 23 passed, 0 failed, 0 refused |
| `emerald new` with each template, then `check`, `lint`, `test` | All five pass |
| Quick start step 1 in a clean home folder | `emerald doctor` prints `ready` |
| `blood test apps/emerald/ thox/` on an Apple silicon Mac | 52 passed, 0 failed, 0 refused |
| `blood test pkg/ui/tokens/` | 80 passed, 0 failed, 0 refused |
| `blood build --dev blood.drive.main` | The recoloured engine builds and runs |

Full results and what was not tested: `docs/emerald/VALIDATION.md`.

## Provenance

| Recorded by | What | Kept |
|---|---|---|
| PR #2 lane, commit `106aeef`, no toolchain available to it | README framing, product experience, brand mapping, roadmap, reviews, plugin 0.1.0 | All of it. Skill names kept; skill text combined in plugin 0.2.0 |
| Claude lane, tested on Linux x86-64 | `emerald` command, colours, logo, agents, user docs, validation | All of it. A separate `plugins/emerald` was folded in before it was pushed |

Three statements in the PR #2 handoff no longer hold: the `emerald` command now exists, the toolchain runs, and the UI is recoloured. Its `docs/assets/emerald.svg` was removed because it drew the word BLOOD under the title Emerald; the `emerald-dark` and `emerald-light` files replace it.

## Compliance

| Section | State |
|---|---|
| Description, README, badges | present |
| LICENSE, NOTICE.md | present |
| User guide, quick start, development, screenshots | present |
| Agent handoff | present |
| Release | present: `emerald-v0.3.0`, `emerald-v0.2.0` and `emerald-v0.1.0`, developer releases |
