---
name: emerald-team-handoff
description: Plan, delegate, coordinate, review, and hand off multi-agent engineering work in THOX Emerald with clear ownership and evidence.
---

# Emerald agent-team handoff

The lead agent remains accountable for the integrated result. Delegation does not transfer product authority or remove the need for independent review.

## Team roles

| Role | Owns | Must return |
|---|---|---|
| Lead / integrator | Scope, architecture, interfaces, integration, final acceptance | Integrated plan, decisions, evidence, handoff |
| Discovery / systems architect | Existing-system inventory and architecture | Facts, diagrams, risks, decision record |
| Application engineer | Assigned implementation slice | Commits, changed files, tests, known gaps |
| UI / TXF engineer | User experience, accessibility, brand implementation | Screens, token provenance, accessibility results |
| Quality engineer | Test strategy, automation, regression, parity | Test matrix, commands, raw results, defects |
| Security reviewer | Threat model, dependencies, auth, data boundaries | Findings by severity, evidence, remediation |
| Release / operations engineer | Build, packaging, deployment readiness, rollback | Build provenance, runbook, release checklist |

## Delegation protocol

Every assignment includes objective/user outcome, scope and exclusions, owned paths, dependencies/interfaces, acceptance criteria, required tests, artifacts, branch/worktree, and escalation conditions.

## Concurrency rules

- Parallelize independent discovery, test design, security review, and isolated implementation.
- Give each code-writing agent a separate branch or worktree.
- Never let multiple agents edit the same shared files concurrently.
- Lead owns shared schemas, architecture decisions, integration, and conflict resolution.
- Agents do not merge, deploy, publish, delete data, rotate secrets, or alter production routing unless explicitly authorized.
- Review every returned commit and diff. A completion summary without evidence is not proof.

## Standard handoff record

Use this YAML shape for each delegated assignment:

    handoff_version: 1
    task_id: "<stable-id>"
    agent:
      role: "<role>"
      owner: "<agent-or-human>"
    status: "proposed | in_progress | blocked | implemented | tested | reviewed"
    branch: "<branch-or-worktree>"
    base_commit: "<sha>"
    head_commit: "<sha>"
    scope:
      included: []
      excluded: []
    changes:
      - path: "<repo-relative-path>"
        summary: "<change>"
    decisions:
      - id: "<ADR-id>"
        decision: "<decision>"
        rationale: "<why>"
    tests:
      - command: "<exact command>"
        result: "passed | failed | skipped"
        evidence: "<log path or artifact>"
    security:
      findings: []
    known_gaps: []
    blockers: []
    next_actions:
      - owner: "<role-or-person>"
        action: "<specific action>"
    acceptance:
      criteria_met: []
      criteria_unmet: []

Use not_run or unknown when no evidence exists. Never convert a skipped test into a pass.

## Integration and review

1. Confirm branch base and scope.
2. Inspect full diff and check scope boundaries.
3. Re-run targeted tests in the integrated checkout.
4. Resolve interface mismatches and duplicate abstractions.
5. Run complete project finish gates once integration is stable.
6. Obtain independent security and quality review for material changes.
7. Update project docs and root handoff.
8. Report merged, deployed, and accepted as separate states.

## Durable project handoff

Maintain .agents/HANDOFF.md as the authoritative continuation record. It must contain verified architecture, branch and commits, active workstreams/owners/status, decisions, changed paths, exact test evidence, security/privacy findings, limitations, blockers, and prioritized next actions.

Update the handoff after each integrated milestone so another agent can resume without asking the user to repeat context.
