# Pocket

> Precise subagent delegation for task-by-task development execution.

Pocket ensures every delegation has a complete contract (Pocket Packet) that specifies exactly what must be done, how to verify it, and when to escalate. It is designed to be used with Gemini CLI when executing multi-task implementation plans.

## Core Principle
**Every delegation is a contract. The packet is the contract. No packet, no spawn.**

## 6 Iron Laws (MANDATORY)

These are non-negotiable rules to ensure delegation quality:

1. **NO PACKET = NO SPAWN**: Never delegate without a structured Pocket Packet.
2. **NO SKIP THE GATE**: Entry gate checklist must pass before any spawn.
3. **NO TRUST WITHOUT EVIDENCE**: Always verify via explore-based reviewers.
4. **NO AMBIGUOUS PROMPT**: Every prompt follows sandwich structure + attention rules.
5. **NO SILENT ESCALATION**: Every `BLOCKED`/`NEEDS_CONTEXT` has explicit reason + next action.
6. **NO SILENT REFERENCE**: Every decision must cite the specific reference that informed it.

## When to Use

Trigger Pocket on **execute plan**, **delegate tasks**, or **dispatch subagents** when:
- You have an implementation plan with 2+ independent tasks.
- Tasks can be executed one-by-one (not requiring tight coupling).
- You need to delegate work to subagents.

## The Pocket Packet

Every subagent spawn requires a 9-field structure to ensure clarity and accountability:

1. **OBJECTIVE**: Single bounded task.
2. **REFERENCES LOADED**: Mandatory citations of reference files.
3. **WHY THIS AGENT**: Choice of agent (`general-purpose` | `Explore`) and model tier.
4. **SANDWICH CONTEXT**: Critical constraints at high-attention positions (start/end).
5. **DELIVERABLE**: Exact output format and verification checklist.
6. **QUALITY BAR**: Must-have and must-not-have criteria.
7. **STOP CONDITIONS**: Specific "done", "uncertain", and "escalate" markers.

## Two-Stage Review Process

All delegated work must undergo a two-stage validation:
- **Stage 1: Spec Compliance**: An `Explore` agent verifies if the subagent delivered what was specified.
- **Stage 2: Code Quality**: An `Explore` (or specified) agent verifies technical excellence and pattern consistency.

## Reference Guide

Detailed documentation is available in the `references/` directory:

| Reference | Purpose |
|-----------|---------|
| [Iron Laws](./references/iron-laws.md) | Deep dive into mandatory enforcement. |
| [Entry Gate](./references/entry-gate.md) | Pre-dispatch checklist and decision tree. |
| [Pocket Packet](./references/pocket-packet.md) | Field-by-field guide to packet construction. |
| [Sandwich Prompt](./references/sandwich-prompt.md) | Attention-optimized prompting mechanics. |
| [Agent Routing](./references/agent-routing.md) | Agent and model selection matrix. |
| [Status Handling](./references/status-handling.md) | Categorization for `BLOCKED` and `NEEDS_CONTEXT`. |
| [Two-Stage Review](./references/two-stage-review.md) | Mandatory review protocol. |

## Installation

Add this skill to your Gemini CLI configuration:

```bash
# Example command to activate (adjust based on your local setup)
gemini skill activate pocket
```

## License

Refer to the repository's root for license information.
