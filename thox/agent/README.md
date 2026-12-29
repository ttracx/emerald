# Emerald Agent

A small coding agent for the terminal, written in Emerald. It works with a model you run, reads one folder, and asks before it changes a file or runs a command. It is one program of about 3 MB.

![The agent asking to change a stylesheet. Two standards problems are listed above the change, and Don't allow is selected.](../../docs/previews/agent-approve.png)

*The approval screen. The model's replies here are scripted.*

## Start

You need a model that speaks the OpenAI chat format and can call tools, such as one in Ollama, llama.cpp or vLLM.

```sh
blood build agent.main -o "$HOME/.blood/bin/emerald-agent"
emerald-agent my-project --model NAME
```

The address defaults to Ollama's, `http://127.0.0.1:11434/v1`. Set `--url`, or `EMERALD_AGENT_URL`, `EMERALD_AGENT_MODEL` and `EMERALD_AGENT_KEY`.

| Key or command | Does |
|---|---|
| Enter, Ctrl+J | Send, new line |
| Tab, then Enter | Choose an answer. Enter alone means no |
| Esc | Stop the work, or answer no |
| PgUp, PgDn | Scroll the conversation, or a long change you are asked about |
| `/undo` | Take back the last change |
| `/retry` | Ask again after a failure |
| `/rules`, `/theme`, `/clear`, `/quit` | Standards, dark or light, start over, leave |

## Without the screen

```sh
emerald-agent ask "Where is the price worked out?" --root my-project --model NAME
emerald-agent lint src/
emerald-agent rules
emerald-agent review new --product Notes --task "Find last week's note" --source page.html --out review/
emerald-agent review check review/review.json
```

`ask` can't change or run anything. `lint` and `review check` exit 1 when they find problems, so a script can stop on them.

## Standards built in

`rules` prints 16 short rules for code, TXF screens and Quiet Precision. The model gets them in every conversation, and a checker looks for the 6 a program can find: secret keys, filler text, retired greens, removed focus rings, emoji and claims nobody could prove. Problems appear above a change before you approve it. The other 10 need a person.

`review` keeps the record of a Quiet Precision design review: two versions, one task, and what the evidence supports. Claims about people or real objects stay pending until someone observes them. It reads and writes the `quiet-precision/review-1` format.

## What it does to keep you in charge

| Risk | What happens |
|---|---|
| The model says it changed something and didn't | After each request the program states what really happened, from its own count |
| The model answers from imagination | The screen says it answered without looking at the workspace |
| Your code leaves the machine | The place is worked out from the address. Anything off this machine is shown to you first |
| You press Enter too soon | The selected answer starts on "Don't allow" |
| A file changes while you decide | The edit is refused, and so is an undo |
| Command output tries to control the terminal | It is spelled out as text |

![The model says it changed a file. Below it, in red, the program says no file was changed.](../../docs/previews/agent-truth.png)

## Limits

- **An approved command has your full access.** There is no sandbox. The rules about folders and secret files cover the agent's own tools, not commands.
- "Local" means the address is this machine. A gateway there could pass your text on; the agent can't see that. It does recognise Ollama's cloud models by name.
- There is no `https`. Blood's TLS is unaudited, so a key should not travel through it. Hosted models need a gateway on your machine.
- Answers arrive whole, not word by word. Conversations are not saved.
- Small models make mistakes and report them badly. Read the change, not the summary.
- Tested on Linux only. See [the validation report](../../docs/emerald/VALIDATION.md).

## Change it

| File | Holds |
|---|---|
| `standards.blood` | The rules and the checker |
| `prompt.blood` | What the model is told |
| `tools.blood` | What the model can do, and where |
| `session.blood` | The conversation as a state machine, with no waiting in it |
| `screen.blood` | The screen, drawn from the state alone |
| `place.blood`, `wire.blood` | Addresses and the chat format |
| `review.blood` | Design review records |
| `main.blood` | Commands, keys and the background task |

`blood test thox/agent/` runs 20 tests. None needs a model or a terminal.
