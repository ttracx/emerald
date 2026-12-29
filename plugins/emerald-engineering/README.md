# Emerald Engineering Plugin

Claude Code plugin for THOX Emerald. It provides one task-led entry point and three specialist workflows, aligned to the normative THOX TXF 5.1 experience standard and [Emerald Product Experience](../../docs/PRODUCT_EXPERIENCE.md):

- emerald: lead orchestrator and task router.
- emerald-create-app: new application delivery.
- emerald-convert-app: existing application conversion and modernization.
- emerald-team-handoff: multi-agent coordination and durable handoffs.

## Install from a local checkout

    claude --plugin-dir ./plugins/emerald-engineering

For repository-based installation, use the supported Claude Code plugin marketplace workflow for the installed Claude Code version. This directory is the plugin root.

## Skill invocation

Use the skill names directly in a Claude Code session:

- /emerald
- /emerald-create-app
- /emerald-convert-app
- /emerald-team-handoff

The master skill routes requests to Create, Convert, or Resume and the existing skills/blood/SKILL.md language workflow. It uses the shared states Discovered, Planned, Delegated, Implemented, Verified, Blocked, and Accepted. The plugin does not replace upstream compiler documentation. TXF authority and token-pack version distinctions are documented in ../../docs/brand/TXF.md. The software-specific Quiet Precision application is defined in ../../docs/PRODUCT_EXPERIENCE.md. Quiet Precision review findings and the proposed first-run study live in ../../docs/reviews/quiet-precision/.

## Operating model

The lead agent owns the integrated plan and final acceptance. Specialist agents work in bounded scopes, use separate branches or worktrees when editing concurrently, and return evidence plus a handoff. Only the integrator changes shared files or resolves cross-agent conflicts. No agent claims a test, deployment, or acceptance it did not perform.

## Compatibility

Skills use Markdown frontmatter and the Agent Skills directory convention. The Claude Code manifest is intentionally minimal; tool permissions and MCP connections remain governed by the host environment and user authorization.
