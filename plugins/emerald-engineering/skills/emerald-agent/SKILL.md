---
name: emerald-agent
description: Run, configure or extend Emerald Agent, the THOX coding agent for the terminal written in Emerald. Use when someone wants a local or private coding agent, wants its model or tools changed, or wants files checked against the THOX code, TXF and Quiet Precision standards.
---

# Emerald Agent

`emerald-agent` is a coding agent in a terminal. It uses a model the person runs, reads one folder, and asks before it changes a file or runs a command.

## Install and start

In a clone of https://github.com/ttracx/emerald:

```sh
blood build agent.main -o "$HOME/.blood/bin/emerald-agent"
emerald-agent my-project --model NAME      # or: emerald agent my-project --model NAME
```

The model needs an OpenAI-style chat address and support for tools. The default address is Ollama's, `http://127.0.0.1:11434/v1`. Change it with `--url`.

**If it answers without opening files,** the model is not calling tools. The screen says "Answered without looking at the workspace." Try another model before changing the agent.

## Use it from another agent or a script

| Command | Gives |
|---|---|
| `emerald-agent lint PATH...` | One line per problem; exit 1 if there are any |
| `emerald-agent rules` | The standards, marked where a program checks them |
| `emerald-agent ask "QUESTION" --root DIR --model NAME` | One answer. It can't change or run anything |
| `emerald-agent review check FILE` | Whether a design review's record holds together |

Run `lint` on what you changed before calling work finished. It checks 6 of the 16 rules; read the rest and judge them yourself. To write about a forbidden value, put `standards: allow S1` on that line, with the rule's own id.

## What it promises

Keep these if you change it. Each has a test in `thox/agent/agent_tests.blood`.

- Nothing is written or run before the person says yes. Enter alone means no.
- It stays in its folder, links included. It does not open `.git`, `.env` or key files with its own tools. An approved command can, so read commands before approving them.
- The place it names is worked out from the address. Anything off this machine is reviewed before the first message.
- "Stopping" stays on screen until the work has ended.
- An edit is refused if the file changed while the person was deciding. So is an undo.

## Extend it

| To change | Edit |
|---|---|
| A standard or a check | `thox/agent/standards.blood` |
| What the model is told | `thox/agent/prompt.blood` |
| A tool | `thox/agent/tools.blood`: add it to `TOOLS_JSON` and `plan_or_fail` |
| What happens next in a conversation | `thox/agent/session.blood` |
| The screen | `thox/agent/screen.blood` |

A new tool that writes, runs, sends or spends has to come back from `plan` as something the person approves. Write the refusal test first.

Finish with `blood test thox/agent/`, then use it once in a real terminal, in a wide and a narrow window.
