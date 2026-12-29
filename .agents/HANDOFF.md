# Agent handoff: Emerald

Last verified: 2026-12-28 by Claude; TXF component branch updated 2026-12-28
Policy: THOX-REPO-001 v1.0

## Status

- Done: `emerald` 0.1.0 (new, convert, handoff, doctor), TXF colours in the UI kit, terminal tokens and engine output, logo and icons, one plugin with four skills and two agents, docs. The workstreams of PR #2 (brand mapping, product experience, plugin) are merged into this
- In progress: reusable TXF 5.1 Quiet Precision component profile on `feat/txf-quiet-precision-kit`; draft PR #3 is open and unmerged.
- Next: obtain compiler access, run token tests and component checks, launch the showcase, then complete keyboard/screen-reader and reduced-motion review before requesting PR review.
- Independent next product task after component validation: run `emerald convert` on one real THOX app and port it with the `emerald-convert-app` skill, starting with fixtures.

## Key files

| Path | Role |
|---|---|
| `apps/emerald/main.blood` | Verb dispatch and the hand-over to the engine |
| `apps/emerald/convert.blood` | Dependency map and port plan |
| `apps/emerald/templates.blood` | What `emerald new` writes |
| `apps/emerald/emerald_tests.blood` | Tests for all of it |
| `plugins/emerald-engineering/skills/emerald/SKILL.md` | Where an agent starts writing Emerald |
| `pkg/ui/view.blood` | UI accent, `Theme.dark` and `Theme.light` |
| `pkg/ui/tokens/theme.blood` | Terminal accent |
| `compiler/diag/render/human.blood` | Engine output colours |
| `docs/brand/TXF.md` | Colour and mark rules, with their TXF sources |
| `docs/PRODUCT_EXPERIENCE.md` | Quiet Precision requirements for anything a person sees |
| `pkg/ui/tokens/txf.blood` | Emerald-owned TXF 5.1 semantic color profile, independent of the UI runtime |
| `pkg/ui/kit/txf.blood` | Reusable action, status, surface, callout, divider and recovery components |
| `pkg/ui/tokens/txf_tests.blood` | Calculated contrast and semantic-separation regression tests |
| `pkg/ui/examples/txf_quiet_precision.blood` | Runnable component showcase (not yet runtime-verified) |
| `docs/brand/EMERALD-TXF-QUIET-PRECISION.md` | Software-specific TXF variant and Quiet Precision component contract |
| `docs/brand/TXF-COMPONENTS.md` | Component API quick reference |
| `docs/DEVELOPMENT.md` | Architecture, changed upstream files, sync steps |
| `docs/emerald/DECISIONS.md` | Why things are the way they are |
| `docs/emerald/QUEUE.md` | Ordered work after Next |

## Conventions

- Naming: `Emerald` in prose, `emerald` for the command. Source files stay `.blood`
- Commit style: `emerald: what changed`, straight to `dev`, no pull request
- Checks run locally. Do not add or rely on GitHub Actions
- Test: `blood test apps/emerald/`
- Finish: `blood check apps/emerald && blood lint apps/emerald && emerald handoff .`
- Build: `blood build emerald.main -o "$HOME/.blood/bin/emerald"`
- For Blood code and the compiler, follow `AGENTS.md`, `skills/blood/SKILL.md`, `docs/style.md` and `docs/invariants.md`
- One lane per file at a time, each on its own branch or worktree. The lead integrates
- Never edit upstream files for style. Every changed line is a future merge conflict

## Current TXF component branch

- Branch: `feat/txf-quiet-precision-kit`
- PR: https://github.com/ttracx/emerald/pull/3 (draft, open, unmerged)
- Scope: 11 changed files, 25 commits ahead of `dev`, 0 behind at last comparison.
- Source and documentation were fetched back from GitHub for review. Primary-action foreground contrast was independently calculated at 6.10:1 dark and 5.31:1 light.
- No Blood compiler, token unit tests, native rendering, keyboard/screen-reader audit, reduced-motion check or participant study has run for this branch. Do not report the component kit as tested or accepted.
- The THOX workstation tool endpoint returned 429; the connected Desktop Commander account had reached its monthly usage limit. Local verification remains blocked.

## Blockers and open questions

- No release exists. It needs binaries for each platform; only Linux x86-64 could be built here
- macOS, Linux arm64 and Windows are untested. Whoever has the machine can run the quick start
- `docs/assets/ui.png` still shows the red UI. A new capture needs a Mac or a Linux desktop with Vulkan
- TXF 5.1 is the standard; its token file still calls itself TXF 5.0, pack 0.2.0. Not a conflict, do not "fix" it
- Open pull request #1 is ImgBot's image compression. It touches icons this work replaced; close it or let it rebase
- The Quiet Precision review and first-run study are written from source reading. No participant has been tested
- The name Emerald has had no trademark check

## Assignments

An assignment is a request, not proof that anyone ran it.

| Lane | Task | Inputs | Exit evidence | Stop |
|---|---|---|---|---|
| Claude | Port one real app with the `emerald-convert-app` skill | An app Tommy names, `docs/USER_GUIDE.md` | Commit, fixtures matched out of total | A `review` dependency has no answer |
| Codex | Sync `dev` with Blood upstream | `docs/DEVELOPMENT.md` sync steps | Base and head commit, `blood test apps/emerald/` output | A conflict outside the listed files |
| Hermes | Run the quick start on macOS | `docs/QUICKSTART.md` | `emerald doctor` output ending in `ready`, macOS version | The installer refuses the checksum |
| Muse | Draft a short post on what Emerald is | `README.md` | Draft text, not published | A claim the README does not make |
| DigitalHumans | Check brand green, logo and wording | `docs/assets/emerald-dark.svg`, `docs/previews/web-template.png` | Findings list | A change to THOX.ai marks is needed |

## Evidence

| Command | Result |
|---|---|
| `blood test apps/emerald/` | 9 passed, 0 failed, 0 refused |
| `emerald new` with each template, then `check`, `lint`, `test` | All four pass |
| Quick start step 1 in a clean home folder | `emerald doctor` prints `ready` |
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
| Release | missing |
