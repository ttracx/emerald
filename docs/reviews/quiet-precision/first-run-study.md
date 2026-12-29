# Emerald first-run and recovery study

**Owner:** Emerald product/engineering lead  
**Review method:** Quiet Precision software experience study  
**Status:** Proposed protocol. No participants recruited or tested.

## Task

Give a developer who has not used Emerald this prompt:

> Start a new project with Emerald and show me how you would continue the work with an agent team.

Do not explain the interface before the first attempt. Record the first click or command, time to first successful project action, help requests, wrong turns, and recovery.

Then give a second task:

> An agent's work is blocked. Find out why, identify the next owner, and resume the project without repeating discovery.

## Competing needs

- **Focus:** Minimize time to the first useful action.
- **Tension:** Keep specialist control and technical transparency without overwhelming first-time users.
- **Purpose:** Preserve enough durable state that a new session or agent can continue accurately.

## Compare

- **A (current documentation):** README + plugin README + direct skill names.
- **B (proposed task-led flow):** One /emerald entry point with Create, Convert, and Resume routes; status and evidence visible in .agents/HANDOFF.md.

Keep repository revision, developer task, machine, compiler version, and time limits stable. Counterbalance which flow is shown first where possible.

## Measures

- First action selected without help.
- Time to first successful toolchain/project action.
- Number of incorrect routes or repeated steps.
- Completion of create/convert/resume task.
- Ability to state current status and next accountable owner.
- Ability to distinguish authored, delegated, implemented, tested, reviewed, merged, deployed, and accepted.
- Confidence and perceived clarity, captured in participant's own words.

## Failure and recovery cases

1. Compiler is unavailable or unsupported on the host.
2. Agent runtime cannot load the plugin.
3. Specialist agent returns a summary without commit/test evidence.
4. Two agents modify the same shared file.
5. A task resumes from a stale handoff.
6. An application conversion fails parity checks.
7. A security or privacy gate blocks release.

For each, record whether the interface explains the actual cause, preserves work, names the owner, and provides a safe next action.

## Retirement / adoption criteria

Set numeric thresholds with the product owner before recruiting participants. Do not claim flow superiority from a single walkthrough. Adopt the proposed entry flow only if it improves first-action success and resume accuracy without increasing wrong turns, hidden state, or user confusion.

## Evidence boundaries

This protocol is AUTHORED. No participant or bench evidence exists. Screenshots, click traces, timings, and participant statements must be captured from actual sessions and classified as MEASURED. Simulated walkthroughs must be labeled SIMULATED and cannot stand in for participant evidence.