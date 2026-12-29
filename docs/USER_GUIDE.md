# Emerald user guide

Emerald is for people and coding agents who want small native programs, JSON APIs and web apps with tests from the first minute. To install it, follow the [quick start](QUICKSTART.md).

## Two commands

`emerald` handles `new`, `convert`, `handoff`, `agent`, `doctor`, `version` and `help`. It passes anything else to `blood`, the engine, which does the compiling and testing. `emerald test` and `blood test` are the same run with the same exit code.

The engine has its own `new`. Reach it with `emerald engine new`.

The engine's messages and guides say `blood`. That is expected.

## Create a project

```sh
emerald new PATH [--template cli|api|web|txf|lib] [--name NAME]
```

| Template | Contents | Packages downloaded |
|---|---|---|
| `cli` (default) | Arguments, help text and exit codes | None |
| `api` | Two JSON routes and a typed client | `http` |
| `web` | A page and the same JSON routes in one program | `http`, `html` |
| `txf` | A page built from [TXF Emerald components](../thox/txf/README.md), answered on the server | `http`, `html`, `txf` |
| `lib` | One function and its test | None |

<img src="previews/web-template.png" alt="The web template: a name field, a green Greet button and the API's answer" width="520">

*The `web` template.*

The package name comes from the folder: `My-App` becomes `my_app`. Pass `--name` to choose another. Emerald refuses a folder that already has files in it.

Run `emerald pkg lock` once in `api`, `web` and `txf` projects before testing. All three listen on this machine only.

## Convert an app

```sh
emerald convert SRC [--out DIR] [--name NAME]
```

This reads `SRC` and writes a new project with two extra files:

- `CONVERSION.md` lists languages, dependencies with their Emerald equivalent, and every file to port.
- `conversion.json` holds the same facts for scripts.

**It does not translate code.** A person or agent does the port, following the plan. The `emerald-convert-app` skill describes how.

Each dependency gets a destination:

| Destination | Meaning |
|---|---|
| A package name, or `std` | Emerald has an equivalent |
| `keep` | Leave it in its own language, such as a React front end or a PyTorch model |
| `review` | No known match. Decide before porting code that uses it |

`convert` reads `package.json`, `requirements.txt`, `pyproject.toml`, `Cargo.toml` and `go.mod`. It skips hidden folders, dependency and build folders, links, and files over 4 MiB. Files it could not read are listed in the plan.

## Test the comparison of a port

A port is proven by comparing it with its original. `emerald plant` tests that comparison: it puts one bug at a time into a copy of the package, runs your check there, and reports each bug the check let through.

```sh
emerald plant bugs.txt --in my-port --run 'sh compare.sh'
```

`bugs.txt` lists one bug per line as `name|file|old|new`:

```text
# name|file|old|new
a limit off by one|src/limits.blood|max = 100|max = 101
a line removed|src/main.blood|    check(input)?\n|
```

- `file` is a path inside the package. `old` must be in it exactly once, so that the bug lands on one known line.
- In a field, `\|` is a bar, `\n` a line break and `\\` a backslash. Lines that start with `#` are skipped.
- `COMMAND` is run by the shell inside each copy, so it can build the copy and compare it with the original. Exit code 0 means it saw nothing wrong.

Each bug prints `caught` or `MISSED`, then one line such as `planted=17 caught=17 missed=0`. The exit code is 0 when every bug was caught, 1 when one was missed, a bug no longer fits the source or the check fails on an unchanged copy, and 2 when the request is wrong.

The package is never changed. The copies are made in the system's temporary folder, without `.git`, and removed afterwards; `--keep` leaves them for a look. A `MISSED` line is a missing case in the comparison, or a change that makes no difference to any output. Say which.

It runs every bug with the same command, one after another, and it has been run on Linux only.

## Check a handoff

```sh
emerald handoff [DIR]           # check
emerald handoff [DIR] --write   # start one
```

The check looks for the required sections, a verification date, five filled columns per assignment, key files that exist and no leftover `FILL` markers. It exits 0 when ready and 1 when not. It cannot tell whether what the file says is true.

## Work with an agent

`emerald agent FOLDER --model NAME` opens [Emerald Agent](../thox/agent/README.md), a coding agent for the terminal. It is a separate program; the command tells you how to build it if it is missing.

## Settings

| Variable | Effect |
|---|---|
| `EMERALD_ENGINE` | Path of the `blood` binary to use. Otherwise Emerald looks on `PATH`, then in `~/.blood/bin` |
| `BLOOD_*` | Engine settings, described by `emerald guide packages` |

Emerald sends no data anywhere. The engine goes online only to download packages and compiler versions.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Done |
| 1 | It ran and failed, or the handoff isn't ready |
| 2 | The command was not understood |
| 126, 127 | The engine could not start, or was not found |

Engine verbs return the engine's own code.

## Troubleshooting

| You see | Do |
|---|---|
| `emerald: command not found` | `export PATH="$HOME/.blood/bin:$PATH"` |
| `the blood engine is not installed` | Install it: [quick start, step 1](QUICKSTART.md#1-install) |
| `it is not empty` | Choose another folder; Emerald never writes over files |
| `failed=0 refused=1` | A test did not compile. That is a failure |
| `pkg lock` cannot download | Check access to github.com |

## FAQ

**Why are files called `.blood`?** Emerald uses Blood's compiler releases and packages, and both expect that name.

**Can I use it in production?** No. The language is early pre-alpha and its cryptography is unaudited.

**Do Blood projects work?** Yes. The language is the same, so `emerald test` works in any Blood project.
