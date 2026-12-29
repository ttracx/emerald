---
name: emerald-design-review
description: Review or compare a design with THOX Quiet Precision - a screen, a flow, a page, a device or its companion app - and record what the evidence supports. Use for "review this design", "which version is better", "Focus, Tension, Purpose", or when a product page or demo has to show a real result.
---

# Review a design with Quiet Precision

Start from one moment someone could watch, such as "find the price without scrolling". Compare the current version with one alternative, and claim only what you saw.

## 1. Set it up

```sh
emerald-agent review new --product "Notes" --task "Find last week's note" --source page.html --out review/
```

This copies the file twice, `source/` to keep and `candidate/` to change, and writes a brief and a record. Ask who decides which version is current, and name them in `control.json`. A matching hash shows that a file is the same, not that it is the right one.

## 2. Look through three lenses

| Lens | Write down |
|---|---|
| Focus | The first thing the person reaches for or clicks, and the cue that invites it |
| Tension | The two needs that compete, and what each version costs |
| Purpose | What gets harder when you take one detail away |

Then go through rules Q1 to Q7 from `emerald-agent rules`. When they pull apart, protect the person and their work first, then access, true state and recovery.

## 3. Make one change

Make the smallest change that gives a clear answer. Say beforehand what result would prove it wrong. Then try it twice: once normally, and once with an interruption, such as a lost connection, an old status or a refusal.

Whoever made the change does not check it. Use the `emerald-design-reviewer` agent, or a person.

## 4. Record only what you know

| Evidence | Means | Supports |
|---|---|---|
| AUTHORED | Someone wrote or drew it | Digital claims |
| CALCULATED | Worked out from the design | Digital claims |
| SIMULATED | Run in a model or on sample data | Digital claims |
| MEASURED | Observed on a real build, object or person | All claims |

A claim about a real object (`bench`) or a person (`participant`) stays `pending`, with the next thing to observe, until someone does it. Never fill one in from a simulation, and never write that people found something easy when nobody was asked.

```sh
emerald-agent review pin review/review.json      # after each change to the candidate
emerald-agent review check review/review.json    # exit 0: the record holds together
```

Pinning a new version voids evidence about the old one. That is on purpose.

## 5. Report

Lead with the decision. Then give what changed, what was observed, what is still pending, who decides next, and what would reverse it. A failed alternative is a result, so keep it.

A record that holds together is not a good design, an approval or a release. Those belong to a person.

## When the design is a page or demo that shows a product

- Show one real job from its input to a result someone can check.
- Record the real thing. Keep the uncut original, and say where you shortened it.
- Never let a rendering stand in for a working screen, or sample data for a real one. Label both.
- Give the result as text too, so nobody has to watch a video to get it.
- Publishing, posting and changing prices each need the owner's own yes.
