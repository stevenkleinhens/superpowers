# Codex Selective Activation

This fork keeps Superpowers available for Codex while making activation project-scoped instead of always-on.

## Repository

- Upstream: `https://github.com/obra/superpowers`
- Local path in Skillzone: `upstream/superpowers`
- Branch: `codex-selective-activation`

## Decision

Use a fork.

Rationale:

- Superpowers is a full methodology/plugin repo, not a single skill.
- It includes skills, hooks, scripts, tests, and multi-harness plugin metadata.
- Codex behavior depends on hook activation and project configuration.
- We need reviewable changes that can track upstream.

## What Changed

The Codex SessionStart behavior is inactive by default.

Enable Superpowers per project with either:

```text
.superpowers/enabled
```

or:

```json
{
  "enabled": true,
  "mode": "advisory",
  "tdd": "recommended",
  "worktrees": "ask",
  "subagents": "ask",
  "docsDir": "docs/superpowers"
}
```

Disable with:

```text
.superpowers/disabled
```

or:

```bash
SUPERPOWERS_DISABLE=1
```

## Intended Behavior

For Codex, Superpowers should be advisory by default:

- substantial coding work should use the Superpowers planning and verification workflow
- small questions and direct user instructions should stay lightweight
- worktrees and subagents should ask before use
- project docs should go under the configured docs directory

## Documentation Boundary

The root `README.md` remains the human/LLM entrypoint.

This document records the local Codex-specific fork decision and operational behavior. Broader upstream methodology docs remain under the existing `docs/` and `skills/` trees.

## Validation

Relevant existing test area:

```text
tests/codex-plugin-sync/
```

Before promoting further changes, run the repo's relevant test scripts from the Superpowers checkout and confirm the Codex plugin sync behavior still matches the selective activation design.

## Known Limitations

This fork has not yet been adopted as the default Skillzone workflow.

Treat it as a candidate methodology plugin until a real project test confirms:

- hooks activate only when intended
- advisory mode does not overtake small tasks
- generated docs land in the configured project docs directory
- rollback is clear

