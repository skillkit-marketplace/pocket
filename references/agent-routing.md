# Agent Type + Model Routing

Match agent type and model to task requirements.

## Contents
- [Agent Types](#agent-types)
- [When to Use Each](#when-to-use-each)
- [Model Tiering](#model-tiering)
- [Decision Matrix](#decision-matrix)
- [Routing Examples](#routing-examples)
- [Routing Checklist](#routing-checklist)
- [Anti-Patterns](#anti-patterns)

## Agent Types

| Type | Use For | Tools Available |
|------|---------|-----------------|
| **general-purpose** | Implementation, writing, complex tasks | Full tool access |
| **explore** | Read-only investigation, reviews, audits | Read, search, analyze |

**Key distinction:**
- **general-purpose:** Can read, write, edit, execute
- **explore:** Read-only, cannot modify files

## When to Use Each

### general-purpose

```
✓ Implementation tasks
✓ Writing new code
✓ Modifying existing code
✓ Running tests
✓ Making commits
✓ Complex multi-step tasks requiring tools
```

### explore

```
✓ Spec compliance review
✓ Code quality review
✓ Investigating codebase
✓ Finding patterns
✓ Auditing security
✓ Reading and analyzing without writing
```

## Model Tiering

Match model power to task complexity:

| Task Type | Model | When |
|-----------|-------|------|
| **Mechanical** | haiku | 1-2 files, clear spec, no judgment needed |
| **Mechanical** | sonnet | Well-understood, bounded scope |
| **Integration** | sonnet | Multi-file coordination, pattern matching |
| **Architecture** | opus | Design decisions, complex reasoning |
| **Review** | sonnet | Standard review tasks |
| **Review** | opus | Security-sensitive, high-stakes review |

## Decision Matrix

| Task | Agent | Model | Justification |
|------|-------|-------|---------------|
| Extract function to new file | general-purpose | sonnet | Clear spec, mechanical |
| Implement feature from spec | general-purpose | sonnet | Defined scope |
| Refactor with architectural changes | general-purpose | opus | Design decisions |
| Security audit | explore | opus | High-stakes, thorough |
| Spec compliance check | explore | sonnet | Clear criteria |
| Code quality review | explore | opus | Pattern analysis |
| Investigate unknown codebase | explore | sonnet/opus | Depends on complexity |
| Write tests | general-purpose | sonnet | Bounded, pattern-following |

## Routing Examples

### Example 1: Feature Implementation

```
Task: Add rate limiting to API endpoints
Analysis:
  - Implementation: YES
  - Multi-file: YES (middleware + config)
  - Judgment needed: SOME (where to apply)
  - Complexity: MEDIUM

Routing:
  agent: general-purpose
  model: sonnet
  justification: Integration task with some judgment,
                 standard model sufficient
```

### Example 2: Code Review

```
Task: Review auth layer for security issues
Analysis:
  - Implementation: NO (review only)
  - Read-only: YES
  - Security-sensitive: YES
  - Thoroughness required: HIGH

Routing:
  agent: explore
  model: opus
  justification: Security review requires thorough
                 analysis, no write needed
```

### Example 3: Simple Bug Fix

```
Task: Fix typo in error message in user_service.py
Analysis:
  - Single file: YES
  - Clear spec: YES ("change X to Y")
  - No judgment: YES

Routing:
  agent: general-purpose
  model: haiku
  justification: Mechanical, well-specified,
                 fast model sufficient
```

### Example 4: Complex Refactor

```
Task: Redesign data layer for scalability
Analysis:
  - Implementation: YES
  - Architectural: YES
  - Multiple valid approaches: YES
  - High-impact: YES

Routing:
  agent: general-purpose
  model: opus
  justification: Architecture decision with multiple
                 valid approaches, most capable model needed
```

## Routing Checklist

Before spawning, verify:

- [ ] Task type matched to agent type?
  - Implementation → general-purpose
  - Review/audit → explore

- [ ] Model tier matched to complexity?
  - Mechanical (1-2 files, clear) → haiku/sonnet
  - Integration (multi-file, judgment) → sonnet
  - Architecture (design decisions) → opus

- [ ] Justification documented in packet?

## Anti-Patterns

```
❌ Using general-purpose for reviews (can modify, not read-only)
❌ Using explore for implementation (cannot write)
❌ Using opus for mechanical tasks (waste resources)
❌ Using haiku for architecture (insufficient reasoning)
```
