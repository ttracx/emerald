# Emerald quick start

## 1. Install

You need Git and Clang 16 or newer. On macOS, `xcode-select --install` provides both.

```sh
git clone --depth 1 --branch emerald-v0.1.0 https://github.com/ttracx/emerald && cd emerald
sh tools/install/install.sh --version 0.0.26
export PATH="$HOME/.blood/bin:$PATH"
blood build emerald.main -o "$HOME/.blood/bin/emerald"
emerald doctor
```

The installer downloads the Blood engine from Anomaly's GitHub releases and checks its SHA-256 before unpacking it into `~/.blood`. The next command builds `emerald` from this source. `doctor` ends with `ready`.

Add the `export` line to your shell profile to keep the commands in new terminals.

On Windows, install the engine with [Blood's Windows guide](windows-bootstrap.md). Blood calls its Windows support experimental, and Emerald has not been tested there.

## 2. Make a command-line tool

Leave the clone first, so the new project gets a folder of its own.

```sh
cd ..
emerald new hello && cd hello
emerald test
emerald run -- ada
```

The last command prints `hello, ada`.

## 3. Make a web app

```sh
cd ..
emerald new greeter --template web && cd greeter
emerald pkg lock
emerald test
emerald run
```

Open http://127.0.0.1:8080. `pkg lock` downloads the `http` and `html` packages from GitHub. Press Ctrl-C to stop the server.

## 4. Plan a conversion

```sh
cd ..
emerald convert path/to/your-app --out your-app-emerald
```

Read `your-app-emerald/CONVERSION.md`. The original app is not changed, and nothing is translated yet.

Next: the [user guide](USER_GUIDE.md).
