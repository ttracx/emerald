---
name: emerald-team-handoff
description: Pass Emerald work between agents or people, or pick it up. Use when starting on an Emerald repository someone else worked on, when stopping with work left, when splitting a build or port across several agents, or when a handoff needs checking.
---

# Hand off Emerald work

The next agent has the repository and nothing else: no chat, no memory of what you tried. `.agents/HANDOFF.md` has to be enough.

## Pick up

1. Read `.agents/HANDOFF.md`, then `AGENTS.md`.
2. Run `emerald doctor` and `emerald handoff`.
3. Re-run the commands under Evidence before believing them. If a result differs, fix the handoff first.
4. Take an assignment that names your lane. If none does, take Next, and add your row before you start.

An assignment is a request. It does not show that anyone did the work.

## Leave

1. Finish or undo what is half done, then run `emerald check && emerald lint && emerald test`.
2. Update the file. `emerald handoff --write` starts one if there is none.
3. Run `emerald handoff` until it prints `ready` and exits 0.
4. Commit the handoff with the work it describes.

## What the file holds

| Section | Write |
|---|---|
| `Last verified:` | Date and who, `2026-12-28 by Claude`. Change it only after running the checks |
| `## Status` | Done, in progress, and one Next that can start immediately |
| `## Key files` | A table of paths and roles. Each path must exist |
| `## Conventions` | Test, finish and build commands |
| `## Blockers and open questions` | What stops progress and who can answer, or `None` |
| `## Assignments` | One row per lane, all five columns filled |
| `## Evidence` | Each command and the result it gave |

`emerald handoff` checks the structure, the paths and leftover `FILL` markers. It can't check whether what you wrote is true.

## Split work across a team

One row per lane:

| Lane | Task | Inputs | Exit evidence | Stop |
|---|---|---|---|---|
| Porter A | Port `src/total.js` | `CONVERSION.md`, `fixtures/total/` | Commit, `emerald test` output | A `review` dependency is needed |
| Verifier | Compare both versions on every fixture | Porter A's commit | Differences listed, or none | The original will not run |

- Give each file to one lane at a time. Two lanes on one file will overwrite each other.
- Settle shared contracts (`service` definitions, types) in a commit before splitting.
- Exit evidence is something another agent can re-run or open. "Done" is not evidence.
- Stop says when to hand the task back instead of guessing.
- Whoever wrote the code doesn't verify it.

Roles worth separating on a larger job. One agent can hold several, except that nobody reviews their own work:

| Role | Returns |
|---|---|
| Lead | Scope, shared contracts, integration, the final handoff |
| Application engineer | Commits, changed files, tests, known gaps |
| UI and TXF engineer | Screenshots, contrast and keyboard results |
| Quality engineer | Commands, raw results, defects |
| Security reviewer | Findings by severity, with evidence |
| Release engineer | Build steps, checksums, a way back |

Give each writer its own branch or worktree. The lead reads every returned diff and re-runs its checks; a summary is not proof.

## When agents exchange records instead of a file

For tools that pass assignments between runtimes, use this shape. Write `not_run` or `unknown` where there is no evidence.

```yaml
handoff_version: 1
task_id: port-total
agent: { role: application-engineer, owner: codex }
status: implemented        # proposed, in_progress, blocked, implemented, tested, reviewed
branch: port/total
base_commit: 1a2b3c4
head_commit: 5d6e7f8
scope: { included: [src/total.js], excluded: [src/routes] }
changes: [{ path: total.blood, summary: Port of total.js }]
tests: [{ command: emerald test, result: passed, evidence: "passed=6 failed=0 refused=0" }]
known_gaps: []
blockers: []
next_actions: [{ owner: verifier, action: Compare both versions on every fixture }]
```

Keep passwords, tokens, private hostnames and personal data out of the file. It is committed, and often public.

Use the state words from the emerald skill, each with its evidence.
