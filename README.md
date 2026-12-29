<div align="center">

# Emerald

**A THOX engineering environment for building dependable applications.**

*Your AI. Your Data. Your Rules.™*

[Quick start](#quick-start) · [Product experience](docs/PRODUCT_EXPERIENCE.md) · [TXF brand system](docs/brand/TXF.md) · [Engineering plugin](plugins/emerald-engineering/) · [Roadmap](docs/EMERALD_ROADMAP.md) · [Upstream Blood](https://github.com/anomalyco/blood)

</div>

Emerald is the THOX-branded engineering experience built on the [Blood programming language](https://github.com/anomalyco/blood). It brings application creation, modernization, verification, and coordinated agent work into one deliberate workflow while preserving the upstream compiler, language, license, and technical provenance.

Emerald is more than a color treatment. Its product experience follows THOX Experience Fabric (TXF) 5.1 and Quiet Precision: make the next action clear, make system state truthful, keep complexity legible, and make recovery part of the workflow.

## What Emerald provides

| Workflow | Outcome |
|---|---|
| **Create** | Define the product contract, choose a supported architecture, scaffold a new application, and verify it in vertical slices. |
| **Convert** | Inventory an existing application, establish behavior and performance baselines, migrate incrementally, and prove parity. |
| **Coordinate** | Delegate bounded work to specialist agents with explicit ownership, interfaces, acceptance criteria, and evidence. |
| **Resume** | Continue from a durable handoff that identifies decisions, commits, test results, blockers, and the next owner. |
| **Verify** | Keep implementation, testing, review, merge, deployment, and acceptance as separate states. |

## Quick start

**One entry point:** `/emerald`.

1. Install the upstream Blood toolchain using the instructions in the [upstream setup section](#upstream-blood-language-documentation).
2. From this repository, load the plugin in a compatible Claude Code session:

   ```sh
   claude --plugin-dir ./plugins/emerald-engineering
   ```

3. Invoke `/emerald` and describe the outcome. The lead skill routes the work to Create, Convert, or Resume.
4. For language/compiler work, follow the upstream `skills/blood/SKILL.md`, `docs/style.md`, and `docs/invariants.md` requirements.

The compiler executable remains `blood`. An `emerald` CLI alias or rename has **not** been implemented. Plugin loading and compiler tests must be run in a compatible local environment before this workflow can be considered runtime-verified.

## THOX experience and brand

Emerald follows the normative **THOX TXF 5.1** experience standard. The canonical token pack is currently metadata-labeled TXF 5.0, version 0.2.0; that metadata does not supersede the normative TXF 5.1 specification.

- **Primary green:** `#05A451`
- **Dark interactive accent and focus:** `#37C77A`
- **Light-mode action:** `#047C3D`
- **Typography:** Inter and JetBrains Mono
- **Expression:** neutral, legible surfaces; restrained green for primary actions and selection; semantic status colors only where their meaning is clear.

Quiet Precision is applied as a software experience discipline, not as a hardware styling preset. Start with the user’s task, show only supportable state, preserve a clear recovery path, and change visual expression only when it improves recognition or use. Read the [product experience standard](docs/PRODUCT_EXPERIENCE.md) and [TXF mapping](docs/brand/TXF.md).

## Engineering principles

- **Preserve provenance.** Emerald is a THOX-branded fork and workflow layer. Retain upstream attribution, license, notices, and technical limitations.
- **Use supported capabilities.** Do not claim a platform, runtime, compiler feature, or integration until it is implemented and tested.
- **Build in vertical slices.** Deliver a complete user outcome with its tests, accessibility, security, and documentation.
- **Migrate with evidence.** Establish a baseline before conversion and keep rollback possible until parity is accepted.
- **Coordinate without ambiguity.** Give each workstream one owner, bounded scope, a known branch, and a testable return contract.
- **Tell the truth about status.** A commit is not a test; a passing test is not independent review; a merge is not deployment; deployment is not acceptance.

## Project status

Emerald’s current work establishes repository identity, TXF brand mapping, Quiet Precision product-experience guidance, and the Emerald Engineering plugin foundation. It does not yet establish production readiness.

The inherited Blood language is **pre-alpha** and may change incompatibly before 1.0. Its ownership checker has known gaps, and inherited cryptography and TLS are unaudited. Do not use those components as production security guarantees. Review the upstream security and release documentation before adopting the toolchain.

## Repository guide

| Path | Purpose |
|---|---|
| [`plugins/emerald-engineering/`](plugins/emerald-engineering/) | Lead, create-app, convert-app, and team-handoff skills |
| [`docs/PRODUCT_EXPERIENCE.md`](docs/PRODUCT_EXPERIENCE.md) | Quiet Precision and TXF software experience requirements |
| [`docs/brand/TXF.md`](docs/brand/TXF.md) | Emerald brand mapping and token authority |
| [`docs/reviews/quiet-precision/`](docs/reviews/quiet-precision/) | Source critique and proposed first-run/recovery study |
| [`docs/EMERALD_ROADMAP.md`](docs/EMERALD_ROADMAP.md) | Phased roadmap and release gates |
| [`.agents/HANDOFF.md`](.agents/HANDOFF.md) | Durable engineering state and continuation record |
| [`skills/blood/`](skills/blood/SKILL.md) | Upstream language guidance |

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
