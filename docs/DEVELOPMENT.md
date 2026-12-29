# Developing Emerald

This page covers what THOX.ai adds to Blood. For the compiler, standard library and packages, use [Blood's own guide](compiler-workflow.md).

## Architecture

```mermaid
flowchart LR
  P[Person or agent] --> E[emerald]
  S[Plugin skills] --> P
  E -->|new| T[Templates] --> D[New project]
  E -->|convert| I[Inventory] --> C[CONVERSION.md and conversion.json]
  E -->|handoff| H[.agents/HANDOFF.md check]
  E -->|any other verb| B[blood engine]
  B --> D
```

`emerald` uses only `std`, so it builds with one command and depends on no package. It replaces its own process with `blood` for engine verbs, which keeps exit codes, signals and terminal behaviour identical.

| File in `apps/emerald/` | Holds |
|---|---|
| `main.blood` | Verbs, flag parsing, exit codes, engine hand-over |
| `scaffold.blood`, `templates.blood` | `new` |
| `convert.blood` | Manifest readers, dependency map, plan |
| `handoff.blood` | Starter file and checks |
| `doctor.blood` | Finding and checking tools |
| `emerald_tests.blood` | Tests on an in-memory file system |

## Set up and test

Follow the [quick start](QUICKSTART.md), then from the repository root:

```sh
blood test apps/emerald/
blood check apps/emerald && blood lint apps/emerald
blood build emerald.main -o "$HOME/.blood/bin/emerald"
claude plugin validate plugins/emerald-engineering
emerald handoff .
```

The components have their own tests: `blood test thox/`, then `blood run gallery.main` to look at them. After changing `thox/txf`, push it, set `TXF_COMMIT` in `templates.blood` to that commit and test a new `txf` project. A project has to take `txf`, `html` and `http` from the same commit, or the engine reports conflicting sources.

After changing a template, also create a project from it and run `check`, `lint` and `test` there. The unit tests don't compile template output.

After changing `routes()` in `convert.blood`, add any new package name to the last test, which guards against pointing at packages that don't exist.

## Try the recoloured engine

The installer fetches Anomaly's build, whose messages are red. To build the engine from this source:

```sh
blood build --dev blood.drive.main -o /tmp/blood-emerald
```

This took about 3 minutes on 2 cores and used about 5 GB of memory. Put the binary beside a copy of `std-store` and set `EMERALD_ENGINE` to its path.

## Changed upstream files

These are the only Blood files Emerald edits. Expect merge conflicts here and nowhere else.

| Files | Change |
|---|---|
| `README.md`, `AGENTS.md`, `.gitignore`, `apps/README.md`, `docs/README.md`, `tools/docs-budget.tsv` | Front page, pointers to Emerald pages, their size caps, and letting the handoff be committed |
| `workspace.blood` | Adds `thox/*` to the packages |
| `pkg/ui/view.blood`, `pkg/ui/gpu/encode.blood` | Accent `#05A451` dark and `#047C3D` light; dark text `#FAFAFA` |
| `pkg/ui/kit/button.blood`, `pkg/ui/kit/badge.blood` | Dark label on the green button; green badge text |
| `pkg/ui/tokens/theme.blood` | Terminal accent |
| `pkg/ui/kit/txf.blood`, `pkg/ui/tokens/txf.blood`, `pkg/ui/tokens/txf_tests.blood`, `pkg/ui/examples/txf_quiet_precision.blood` | New files: TXF components for native windows |
| `pkg/ui/terminal/render.blood`, `apps/bterm/chrome.blood` | Terminal app accent. Destructive buttons stay red |
| `compiler/diag/render/human.blood` | Engine accent and syntax colours. Errors stay red |
| `bench/everyday/todobackend/main.blood` | Sample app accent |
| `site/` styles, icons and three art files | Brand colour. The hidden horror and mascot modes keep upstream's art |
| `*_tests.blood` beside these | Expected colours |

## Bring in new Blood changes

```sh
git remote add upstream https://github.com/anomalyco/blood
git fetch --unshallow origin || git fetch origin
git fetch upstream dev
git merge upstream/dev
blood test apps/emerald/ pkg/ui/tokens/ pkg/ui/kit/ pkg/tui/ compiler/diag/
```

When Blood publishes a new version, change `0.0.26` in `README.md`, `docs/QUICKSTART.md` and the test evidence, then repeat the quick start in a clean home folder.

## Commits

Commit straight to `main` with the prefix `emerald:`. Checks run on your machine; Blood's workflows in `.github/` are kept only to make merges easy. Add `[skip ci]` if Actions are ever switched on.

## README graphics

The banner and the `txf-*` screenshots come from the gallery with its sample data. Capture them again when its look changes: 1280 x 440 for `docs/assets/banner-*.png` and 1120 px wide for screens, both at 2x.

## Known limits

- `convert` reads manifests line by line and misses dependencies computed by code, `setup.py`, Poetry tables, `Gemfile`, Maven, Gradle and SwiftPM.
- Projects from the templates have no toolchain pin. Run `emerald toolchain use X.Y.Z` to add one.
- Results by platform are in [VALIDATION.md](emerald/VALIDATION.md).
