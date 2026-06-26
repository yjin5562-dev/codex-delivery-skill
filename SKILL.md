---
name: codex-delivery-skill
description: "Use this skill for Codex closed-loop delivery: continuing existing projects, reading handoff docs, implementing instead of only planning, verifying real outputs, separating code changes from deployment and live validation, producing delivery summaries, and preventing tasks from stopping at analysis frameworks."
---

# Codex Delivery Skill

Use this skill when the user expects a real delivered artifact, not just advice.

## Workflow

1. Read local handoff, README, rules, and current state before asking for context.
2. Define the concrete deliverable and acceptance check.
3. Implement the smallest complete change.
4. Verify with available commands, preview, tests, file checks, or live checks.
5. Report what changed, where it is, what was verified, and what remains unverified.

## Output

Always include:

- Completed work.
- File paths or URLs.
- Verification commands/results.
- Unverified items and blockers.
- Next best action.

## Do Not

- Do not stop at a plan when implementation is feasible.
- Do not claim completion without evidence.
- Do not overwrite unrelated user changes.
- Do not deploy or push when the user has restricted it.
