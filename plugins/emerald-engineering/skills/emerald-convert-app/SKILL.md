---
name: emerald-convert-app
description: Convert an existing app or service to Emerald, from TypeScript, JavaScript, Python, Rust, Go or another language. Use when someone asks to port, rewrite or migrate code to Emerald or Blood, or asks whether an app could be.
---

# Convert an app to Emerald

`emerald convert` reads the source and writes a plan. It does not translate anything. The port is your work, and it is finished only when both versions agree on the same inputs.

## 1. Check that it should move

Emerald is early pre-alpha with unaudited TLS and cryptography. Say so, and recommend against replacing anything in production, handling payments or holding personal data. Also check the source's licence: a port is a derived work, so keep its licence and copyright notices.

## 2. Plan

```sh
emerald convert ../shop --out shop-emerald
```

The source is never changed. The output folder gets a starter project plus:

- `CONVERSION.md`: languages, dependencies and a checklist of files
- `conversion.json`: the same for scripts. `translated` is always `false`

The inventory reads `package.json`, `requirements.txt`, `pyproject.toml`, `Cargo.toml` and `go.mod` line by line. Compare it with the real manifests; anything unusual can be missed.

For a large app, don't start with the whole list. Pick one part with clear inputs and outputs whose original can run on its own, port it beside the original, and leave the app using the original until someone decides to switch.

Settle every `review` row before porting code that needs it:

- `emerald pkg search WORD` finds a match: use it.
- It is small and pure: port it with tests.
- Otherwise: keep it in its own language behind an HTTP service, and write down why.

`keep` rows stay where they are. Front ends (React, Vue) and machine-learning libraries belong there. Port the backend behind them first, one route or job at a time, so each step can be undone.

## 3. Capture what the original does

Do this before writing any Emerald. Run the original and save real inputs with their outputs under `fixtures/`: normal cases, empty input, bad input and one large case. Remove secrets and personal data. If the original can't run here, say so and treat every result as unproven.

Also note its start time, memory and response times, so you can compare later, and list its data formats, sign-in rules and outside services.

## 4. Port in this order

1. Types. `@derive(std.Json, Eq, Show)`; put rules in a checking constructor.
2. Pure functions, each with a test built from a fixture.
3. Outside dependencies, each as a `service` with a test layer.
4. Edges: routes, commands, storage.

| In the source | In Emerald |
|---|---|
| Exceptions, rejected promises, `Err` | `fails { E }`, `?`, `catch` |
| `null`, `undefined`, `None` | `Option<T>` |
| Injected or mocked dependency | `service` plus `layer`, swapped with `provide` |
| `async` / `await`, goroutines | `std.tasks` scopes, no coloured functions |
| Floats for money | Integers in the smallest unit |
| Silent integer wraparound | A trap, unless you write `@overflow(wrap)` |
| Hash map iteration order | Insertion order in `Map`, until something is removed |

The last two change behaviour without an error message, so test them on purpose.

Tick a file in `CONVERSION.md` only when its tests pass on the original's outputs. With several agents, give each its own files; the plugin's `emerald-porter` agent takes one batch.

## 5. Compare the two versions

Run every fixture through both and compare bytes, or parsed values where order is free. Have someone who didn't write the port do this: the plugin's `emerald-verifier` agent is for that. List each difference as a bug or as a change the person accepted.

Then test the comparison itself with `emerald plant`. List a bug for each kind of thing the port holds (a value in a table, a row dropped, a rounding rule, a separator in the output), one per line as `name|file|old|new`, and run `emerald plant bugs.txt --in PORT --run 'COMMAND'` with the command that compares the port with the original. It plants each bug in a copy and exits 0 only when the command failed on every one. A `MISSED` line is a missing case, or a change no output can show: find out which, and keep the list beside the fixtures so the next change to the port is tested the same way. Beyond the fixtures, send both versions a few thousand random inputs. Where files are shared, let each version read and edit files that the other wrote, including old ones made with features you didn't port. If the original writes a file through a library, the file's form is the library's: indentation, key order, how a number is printed. Write a few lines in the original's language that print the awkward values (an empty list, nested objects, escapes, whole numbers stored as floats) and make that output the expected text of a test. A number printed with a fixed count of decimals is rounded from its exact binary value; multiplying first rounds twice and lands on the wrong side of a half, so take the remainder with `std.f64.fma`.

If the code sorts characters into letters and digits, compare every Unicode character: `std.text.is_alphabetic` counts Roman numerals and similar signs as letters, and some languages count them as numbers.

Check how the app really calls the part, in every caller. One may use a mode the others don't.

Compare speed and memory with the numbers from step 3, and check sign-in, permissions and error responses as well as the happy path.

If data has to move, write a dry run, an integrity check and a tested way back before touching a copy of it. Never migrate live data or change live traffic without explicit permission.

Never delete or edit the original. Switching over is the person's decision.

## 6. Hand it over

Use the emerald-team-handoff skill. Report files ported out of the total, fixtures matched out of the total, and each open `review` row. Don't call the conversion complete while any of those is short.
