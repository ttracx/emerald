<div align="center">

<a href="#quick-start">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.png">
  <img src="docs/assets/banner-light.png" alt="Emerald. Build small, dependable apps with THOX design built in. Your AI. Your Data. Your Rules." width="100%">
</picture>
</a>

[![License: MIT](https://img.shields.io/badge/license-MIT-05A451)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/ttracx/emerald/main?color=05A451)](https://github.com/ttracx/emerald/commits/main)
[![THOX.ai](https://img.shields.io/badge/THOX.ai-05A451)](https://thox.ai)
[![TXF 5.1](https://img.shields.io/badge/TXF-5.1-05A451)](docs/brand/TXF.md)
[![Blood engine 0.0.26](https://img.shields.io/badge/Blood%20engine-0.0.26-3F3F46)](https://github.com/anomalyco/blood)
[![Tested on Linux x86-64](https://img.shields.io/badge/tested%20on-Linux%20x86--64-3F3F46)](docs/emerald/VALIDATION.md)
[![Status: pre-alpha](https://img.shields.io/badge/status-pre--alpha-B45309)](#project-status)

[Quick start](#quick-start) · [Components](#txf-emerald-components) · [Agent](#emerald-agent) · [User guide](docs/USER_GUIDE.md) · [Coding agents](#coding-agents) · [Documentation](#documentation) · [Roadmap](docs/EMERALD_ROADMAP.md)

</div>

Emerald helps people and coding agents build command-line tools, JSON APIs and web apps that compile to one small native program, with tests from the first minute. It is THOX.ai's fork of the [Blood programming language](https://github.com/anomalyco/blood), with project templates, conversion planning, agent handoffs and THOX Experience Fabric (TXF) design added.

> [!WARNING]
> **Emerald inherits Blood's status: early pre-alpha, not for production.** Its cryptography and TLS are unaudited, and there is no backward compatibility before 1.0.

<img src="docs/previews/txf-review.png" alt="A chat page asking for confirmation before a message goes to a hosted service. It names the service, the text, the reason and how long permission lasts." width="100%">

*A screen from the component gallery. Sample data.*

## Quick start

On macOS 15+ (Apple silicon) or Linux (x86-64 or arm64), with Clang 16+ and Git installed:

```sh
git clone --depth 1 --branch emerald-v0.3.0 https://github.com/ttracx/emerald && cd emerald
sh tools/install/install.sh --version 0.0.26
export PATH="$HOME/.blood/bin:$PATH"
blood build emerald.main -o "$HOME/.blood/bin/emerald"
emerald doctor
```

Then make something, outside the clone:

```sh
cd ..
emerald new hello && cd hello
emerald test
emerald run -- ada
```

The [quick start guide](docs/QUICKSTART.md) covers web apps, conversions and Windows.

### Coding agents

There is one entry point: `/emerald`. Describe the outcome, and the lead skill routes it to Create, Convert or Resume. In Claude Code, add the plugin with:

```text
/plugin install emerald-engineering --marketplace ttracx/emerald
```

Any other agent can read [`plugins/emerald-engineering/skills/emerald/SKILL.md`](plugins/emerald-engineering/skills/emerald/SKILL.md).

## The emerald command

| Command | Does |
|---|---|
| `emerald new PATH --template cli\|api\|web\|txf\|lib` | Creates a project with passing tests and a starter handoff |
| `emerald convert SRC --out DIR` | Inventories an app, maps its dependencies and writes a port plan. It does not translate code |
| `emerald handoff [DIR]` | Exits 0 when `.agents/HANDOFF.md` is ready for the next agent |
| `emerald plant BUGS --in DIR --run COMMAND` | Plants each listed bug in a copy of `DIR` and exits 0 only if `COMMAND` fails on every one |
| `emerald agent [FOLDER]` | Opens [Emerald Agent](#emerald-agent), once it is built |
| `emerald doctor` | Checks the engine, Clang, Git and `wasm-ld` |
| `emerald check`, `test`, `run`, `build`, `pkg`, `guide`... | Runs the same verb in the `blood` compiler |

The compiler is still `blood`, source files still end in `.blood`, and settings are still `BLOOD_*`. That keeps Emerald compatible with Blood's compiler releases and packages; the [decision log](docs/emerald/DECISIONS.md) has the reasons.

## TXF Emerald components

About 30 typed components for web screens, in four themes, with no JavaScript. The types hold TXF's rules: a location nobody reported can't be shown as Local, and a control that's off has to say why.

| Files, light theme | Chat, phone | Devices, phone |
|---|---|---|
| <img src="docs/previews/txf-files-light.png" alt="A file list where each file shows whether it is kept on this device, on ThoxMini, in a shared Space or in an unknown place" width="520"> | <img src="docs/previews/txf-phone-dark.png" alt="Chat on a phone in the dark theme, with a dock of four places at the bottom" width="180"> | <img src="docs/previews/txf-phone-light.png" alt="Device cards on a phone in the light theme" width="180"> |

```sh
emerald new my-app --template txf     # start an app that uses them
blood run gallery.main                # see them all, from this repository
```

The [component guide](thox/txf/README.md) lists each one and how it differs from TXF 5.1. For native windows there is a smaller set of [TXF components on Blood's UI toolkit](docs/brand/TXF-COMPONENTS.md). For colours, type and marks, read the [brand mapping](docs/brand/TXF.md) and [product experience standard](docs/PRODUCT_EXPERIENCE.md).

## Emerald Agent

A coding agent for the terminal, written in Emerald. It works with a model you run, asks before it changes or runs anything, and checks each change against THOX's code, TXF and Quiet Precision standards before you approve it.

<img src="docs/previews/agent-approve.png" alt="The agent asking to change a stylesheet, with two standards problems listed above the change and Don't allow selected" width="100%">

*The approval screen. The model's replies here are scripted.*

```sh
blood build agent.main -o "$HOME/.blood/bin/emerald-agent"
emerald agent my-project --model NAME     # any local model that can call tools
```

After each request it states what really changed, from its own count, because models sometimes claim work they didn't do. [Read the guide](thox/agent/README.md) for its limits, including that an approved command has your full access.

## How it fits together

```mermaid
flowchart LR
  P[You or a coding agent] --> E[emerald]
  S[Plugin skills] --> P
  E -->|new| N[App with tests and a handoff]
  E -->|convert| C[Inventory and port plan]
  E -->|check, test, build| B[blood engine]
  E -->|agent| A[Emerald Agent] --> N
  T[TXF Emerald components] --> N
  N --> B --> O[Native program or WebAssembly]
```

## Ways of working

| Workflow | Outcome |
|---|---|
| **Create** | Define the product contract, choose a supported architecture, scaffold a new application, and verify it in vertical slices. |
| **Convert** | Inventory an existing application, establish behavior and performance baselines, migrate incrementally, and prove parity. |
| **Coordinate** | Delegate bounded work to specialist agents with explicit ownership, interfaces, acceptance criteria, and evidence. |
| **Resume** | Continue from a durable handoff that identifies decisions, commits, test results, blockers, and the next owner. |
| **Verify** | Keep implementation, testing, review, merge, deployment, and acceptance as separate states. |

## Engineering principles

- **Preserve provenance.** Emerald is a THOX-branded fork and workflow layer. Retain upstream attribution, license, notices, and technical limitations.
- **Use supported capabilities.** Do not claim a platform, runtime, compiler feature, or integration until it is implemented and tested.
- **Build in vertical slices.** Deliver a complete user outcome with its tests, accessibility, security, and documentation.
- **Migrate with evidence.** Establish a baseline before conversion and keep rollback possible until parity is accepted.
- **Coordinate without ambiguity.** Give each workstream one owner, bounded scope, a known branch, and a testable return contract.
- **Tell the truth about status.** A commit is not a test; a passing test is not independent review; a merge is not deployment; deployment is not acceptance.

## Project status

The `emerald` command, its five templates, TXF Emerald, Emerald Agent and the plugin are tested on Linux x86-64 and an Apple silicon Mac. The `emerald` command, the `cli` template and Emerald Agent are also tested on one Windows 11 PC. Linux arm64, Safari, Firefox and screen readers are untested, and no complete app has been converted yet. The [validation report](docs/emerald/VALIDATION.md) lists what was and wasn't run.

The Blood language's ownership checker has known gaps. Read [its security notes](.github/SECURITY.md) before relying on it.

## Repository layout

| Path | Contents |
|---|---|
| [`apps/emerald/`](apps/emerald/) | The `emerald` command |
| [`thox/`](thox/README.md) | TXF Emerald components, their gallery and Emerald Agent |
| [`plugins/emerald-engineering/`](plugins/emerald-engineering/) | Six skills and three agents for coding agents |
| [`docs/`](docs/README.md) | Emerald's documentation, then Blood's |
| `compiler/`, `std/`, `pkg/` | Blood's compiler, standard library and packages |
| [`skills/blood/`](skills/blood/SKILL.md) | Blood's language guidance for agents |

## Documentation

| Read | For |
|---|---|
| [Quick start](docs/QUICKSTART.md) | Installing and making a first app |
| [User guide](docs/USER_GUIDE.md) | Every command, template and setting |
| [Component guide](thox/txf/README.md) | Building screens |
| [Agent guide](thox/agent/README.md) | Using and changing Emerald Agent |
| [Development](docs/DEVELOPMENT.md) | Architecture, tests and syncing with Blood |
| [Decisions](docs/emerald/DECISIONS.md), [validation](docs/emerald/VALIDATION.md), [queue](docs/emerald/QUEUE.md), [ecosystem map](docs/emerald/ecosystem_map.md) | Why it is this way, what was tested, what's next and what it connects to |
| [Quiet Precision reviews](docs/reviews/quiet-precision/) | Design critique and a proposed first-run study |

**Releases:** [0.3.0 developer release](https://github.com/ttracx/emerald/releases/tag/emerald-v0.3.0), with programs for Linux x86-64, Apple silicon Macs and Windows x64. It adds Windows. [0.2.0](https://github.com/ttracx/emerald/releases/tag/emerald-v0.2.0) added `emerald plant`. [0.1.0](https://github.com/ttracx/emerald/releases/tag/emerald-v0.1.0) was the first.

**Agents picking up work:** start at [`.agents/HANDOFF.md`](.agents/HANDOFF.md).

## License

[MIT](LICENSE), as Blood is. Additions are copyright (c) 2026 THOX.ai LLC. [NOTICE.md](NOTICE.md) covers what THOX.ai LLC owns, its reserved marks and third-party licences. Blood is Anomaly's project; it does not endorse or support Emerald.

## Upstream Blood language documentation

The remainder of this README is retained from the upstream Blood project as the language and compiler reference. Its technical statements, examples, platform requirements, and security limitations describe the inherited upstream project, not new Emerald guarantees. The translated upstream README files are also retained as upstream references and have not yet received a full Emerald localization pass.

---

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.zht.md">繁體中文</a>
</p>

https://github.com/user-attachments/assets/57507bdd-90f0-4909-9957-9301376fa681

> [!WARNING]
> **Blood is early pre-alpha and will change a lot, with no backward compatibility before 1.0.**
> The ownership checker has [known gaps](.github/SECURITY.md#what-blood-does-and-doesnt-protect). The cryptography and TLS are unaudited. **Do not use them in production.**

Blood is a general-purpose programming language. It compiles to native code and WebAssembly.

- **Incremental checks.** `blood check` reuses earlier results, and `blood test` skips tests whose results can't have changed. In Blood's own 3.6 million lines, checking a one-line change to a compiler function took about 0.2 seconds.
- **Easy to test.** Functions list the services they use, such as the file system or the clock, so tests can replace them. The compiler resolves service calls at compile time.
  - **Property-based testing** runs a test with generated input and shrinks failures to small examples.
  - **Model checking** tests a condition in every reachable state of a finite model, using the [`verify`](pkg/verify/) library.
- **Memory safety.** Blood checks ownership at compile time, with no garbage collector and no lifetime parameters.
- **Structured concurrency.** Tasks can race, run in parallel or have a time limit. A scope waits for all of its tasks before it returns.
- **Compile-time code generation.** `@derive` generates JSON, command-line and HTTP code.
- **Batteries included.** The repository includes libraries for [native UI, SQL, HTTP and more](#batteries-included).
- **Small WebAssembly.** Our benchmark module is [25% to 27% smaller than the Rust version](bench/wasm/README.md#size) after gzip compression.

## Get started

Run these commands in a terminal:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

blood new hello && cd hello
blood test
blood run
```

Or paste this prompt into your coding agent:

```text
Set up Blood from https://github.com/anomalyco/blood and read its skill.
```

| Platform | Needs |
|---|---|
| macOS 15+ on Apple Silicon | Xcode Command Line Tools |
| Linux x86-64 | glibc 2.27+, Clang 16+, an Intel Haswell or AMD Zen CPU or newer |
| Linux arm64 | glibc 2.27+, Clang 16+, an AWS Graviton2 or Raspberry Pi 5 CPU or newer |
| Windows 10/11 x86-64 | Experimental, see the [Windows guide](docs/windows-bootstrap.md) |

To build for older CPUs, set `BLOOD_CPU=generic`. WebAssembly builds need `wasm-ld`. See [`docs/targets.md`](docs/targets.md) for all `--target` values.

On macOS and Linux, `blood update` installs the latest release, and Blood downloads the compiler version a project pins if you don't have it. On Windows, run the installer again. To migrate a project across releases on macOS or Linux, run `blood rewrite --to X.Y.Z` (preview; add `--apply` to write); see `blood guide upgrading`. Blood sends no usage data and never checks for updates by itself.

Starting in v0.0.23, Blood keeps its cache outside your projects, in `~/.cache/blood` (`%LOCALAPPDATA%\blood\cache` on Windows). See [how to move, limit or clear it](docs/compiler-workflow.md#the-cache).

## Examples

Paste an example at the end of `main.blood` in the `hello` project and run `blood test`.

### Replace a service in a test

`provide` gives `page_size` an in-memory file system for this test.

```rust
fn page_size() -> u64 needs { std.sys.Fs } {
    let text = std.sys.Fs.read_text("page_size.txt") ?? ""
    std.num.parse_u64(text.trim()) ?? 25
}

test "read the page size from a file" {
    provide { std.sys.MemFs } {
        std.sys.write_text("page_size.txt", "50\n")?
        assert page_size() == 50
    }
}
```

### Find a pagination error

This property test fails because `page_count` rounds down when the last page is partly full.

```rust
fn page_count(rows: u64) -> u64 { rows / 25 }

test "all rows fit on the pages" (seed: u64, mut random: std.Tape) {
    let rows = random.pick(1000)
    assert page_count(rows) * 25 >= rows
}
```

With seed 0, `blood test` shrinks the input from 535 rows to 1 row. Running the printed `--replay` command shows `assertion_failed: 0 < 1`.

### Race two requests

`race` takes the first result, cancels the other simulated request and waits for it to stop.

```rust
test "the faster replica responds first" {
    provide { std.tasks.Tasks.Deterministic } {
        let source = race {
            { std.tasks.sleep(std.time.millis(40))?; "primary" },
            { std.tasks.sleep(std.time.millis(10))?; "replica" },
        }
        assert source == "replica"
    }
}
```

## Batteries included

Blood has its own libraries for native UI, databases, networking, data formats, compression and more. They live in the same repository as the compiler.

### Native apps

The `ui` library draws native windows on the GPU and includes controls, layout, text and animation.

<img src="docs/assets/ui.png" alt="A release checklist app with four switches, a progress bar and a Publish button" width="400">

This code draws the switches and the button, and handles their clicks. The [whole app](pkg/ui/examples/checklist.blood) is 59 lines.

```rust
v.col("card", ui.Box { style: card }) { mut v =>
    for i in 0..4u64 {
        if i > 0 { ui.kit.divider_h(mut v, "d${i}", .Dark) }
        ui.kit.switch(mut v, ITEMS[i], ITEMS[i], s.done[i], .Toggle(i), .Dark)
    }
}
ui.kit.button(mut v, "publish", label, btn, .Dark, .Publish)
```

```rust
fn on(mut s: State, move msg: Msg, move cmds: ui.Cmds<Msg>) -> ui.Cmds<Msg> {
    match msg {
        .Toggle(i) => { s.done[i] = !s.done[i]; s.published = false }
        .Publish => s.published = true
    }
    move cmds
}
```

To run the app:

```sh
git clone https://github.com/anomalyco/blood && cd blood
blood run ui.checklist.main
```

On macOS, `ui` needs Xcode Command Line Tools 16.3 or newer. On Linux, it needs Clang 19 or newer, a Vulkan driver, `wgpu-native` v29 in `/usr/local`, and the development packages for Wayland, XCB, xkbcommon, FreeType, HarfBuzz and Fontconfig. Browser apps use the separate [`ui.web`](pkg/ui/web/) package.

### SQL

`sql` maps query results to structs. This example uses `bsqlite`, a SQLite implementation written in Blood. There is also a PostgreSQL client. To use it in a project, [add the packages](docs/guide/packages.md) `sql` and `sql.sqlite`.

```rust
@derive(sql.Row)
struct Order { customer: str, total: i64 }

test "find orders over 100" {
    provide { std.sys.Clock.Live, sql.sqlite.Memory } {
        sql.exec_script("CREATE TABLE orders(customer TEXT, total INTEGER)")?
        let _ = sql.exec(
            "INSERT INTO orders(customer, total) VALUES(?, ?), (?, ?)",
            [sql.text("Acme"), sql.int(45), sql.text("Beacon"), sql.int(180)],
        )?
        let query = "SELECT customer, total FROM orders WHERE total > ?"
        let rows = sql.query_as<Order>(query, [sql.int(100)])?
        assert rows.len() == 1 && rows[0].customer == "Beacon"
    }
}
```

### HTTP and JSON

`@derive(http.Api)` generates a router and a client from one definition. The test calls the API without opening a socket. This example needs the `http` package.

```rust
@derive(std.Json, Eq, Show)
struct User { id: i64, name: str }

@derive(http.Api)
service Users {
    @http.get(path: "/users/{id}")
    fn get(id: i64) -> User
}

layer Users.Live: Users {
    fn get(id: i64) -> User { User { id, name: "Ada" } }
}

test "get a user" {
    provide { Users.Live, Users.Http.App, http.Call.Loopback } {
        assert Users.Http.Client { base: "http://local" }.get(42)?.name == "Ada"
    }
}
```

### More libraries

| Area | Packages |
|---|---|
| Apps and terminals | [`ui`](pkg/ui/), [`tui`](pkg/tui/), [`terminal`](pkg/terminal/), [`vt`](pkg/vt/), [`motion`](pkg/motion/) |
| Databases | [`sql`](pkg/sql/), [`bsqlite`](pkg/bsqlite/), [`pg`](pkg/pg/), [`redis`](pkg/redis/), [`kv`](pkg/kv/) |
| Networking and monitoring | [`http`](pkg/http/), [`grpc`](pkg/grpc/), [`jsonrpc`](pkg/jsonrpc/), [`otel`](pkg/otel/), [`metrics`](pkg/metrics/) |
| Data formats | [`toml`](pkg/toml/), [`yaml`](pkg/yaml/), [`csv`](pkg/csv/), [`cbor`](pkg/cbor/), [`msgpack`](pkg/msgpack/), [`proto`](pkg/proto/), [`md`](pkg/md/) |
| Compression and archives | [`std.compress`](std/compress/) (deflate, gzip, zstd), [`lz4`](pkg/lz4/), [`xz`](pkg/xz/), [`snappy`](pkg/snappy/), [`zip`](pkg/zip/), [`tar`](pkg/tar/) |
| Text | [`regex`](pkg/regex/), [`diff`](pkg/diff/), [`fuzzy`](pkg/fuzzy/), [`syntax`](pkg/syntax/) |
| Images, audio and math | [`image`](pkg/image/), [`audio`](pkg/audio/), [`color`](pkg/color/), [`math`](pkg/math/) |

### Tools

The `blood` command builds, checks, lints, tests, benchmarks and profiles code. It also manages packages and includes a language server. [Editor support](editors/README.md) covers VS Code, Zed, Neovim and Sublime Text.

## Repository

| Directory | Contents |
|---|---|
| [`examples/`](examples/README.md) | Small programs |
| [`apps/`](apps/) | Applications including [`bgrep`](apps/bgrep/), [`bfd`](apps/bfd/) and [`bjq`](apps/bjq/) |
| [`std/`](std/) | Standard library |
| [`pkg/`](pkg/) | First-party packages |
| [`editors/`](editors/README.md) | Editor setup for VS Code, Zed, Neovim and Sublime Text |
| [`compiler/`](compiler/) | Self-hosting compiler |
| [`bench/wasm/`](bench/wasm/README.md) | WebAssembly benchmarks |
| [`skills/blood/`](skills/blood/SKILL.md) | Instructions for coding agents |

## Issues and license

Bug reports and ideas are welcome in [issues](https://github.com/anomalyco/blood/issues). We're not taking outside pull requests. Report security problems [privately](.github/SECURITY.md).

Blood is [MIT licensed](LICENSE).
