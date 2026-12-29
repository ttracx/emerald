# Emerald Engineering plugin

One entry point and five workflows for building apps with [Emerald](../../README.md), following THOX TXF 5.1 and the [Emerald product experience](../../docs/PRODUCT_EXPERIENCE.md).

| Skill | Use it to |
|---|---|
| `emerald` | Start anything. It covers setup, language rules and TXF colours, and routes to the others |
| `emerald-create-app` | Create a command, API, web app or library |
| `emerald-convert-app` | Port an existing app and prove it still behaves the same |
| `emerald-design-review` | Compare designs with Quiet Precision and record the evidence |
| `emerald-agent` | Run or extend the terminal coding agent, and check files against the standards |
| `emerald-team-handoff` | Resume, split or pass on work |

| Agent | Does |
|---|---|
| `emerald-porter` | Ports the files it is given, with tests from fixtures |
| `emerald-verifier` | Re-runs the evidence and compares both versions. It doesn't fix |
| `emerald-design-reviewer` | Checks a design change it didn't make |

## Install

In Claude Code:

```text
/plugin install emerald-engineering --marketplace ttracx/emerald
```

From a local checkout: `claude --plugin-dir ./plugins/emerald-engineering`.

Other agents can read the `SKILL.md` files directly; they are plain Markdown. The skills call the `emerald` command, so [install it](../../docs/QUICKSTART.md) first.

The plugin has no hooks, no servers and no permissions of its own. Merging, publishing and deploying stay with the person.
