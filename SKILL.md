---
name: clarify-before-acting
description: Use when receiving a code, implementation, or project task that involves writing/modifying code, files, or architecture. Use when scope, approach, or requirements may be ambiguous and require user clarification before acting. Skip for simple factual questions or explicit detailed instructions.
---

# Clarify Before Acting

## Overview

Before executing any project task: analyze requirements, resolve ALL ambiguities with the user, check applicable skills, present the plan, and only execute after explicit approval. **Don't guess — ask.**

**Violating the letter of these rules is violating the spirit of the rules.**

## When to Use

```
User asks for code/project task
    ├─ Simple question / fact lookup? → SKIP
    ├─ Fully explicit step-by-step? → SKIP
    └─ Scope/approach/requirements unclear? → USE THIS SKILL
```

**Trigger:** Any task involving writing code, modifying files, architecture decisions, or design choices where at least one key aspect (scope, approach, constraints, acceptance criteria) is unclear.

**Skip:** Simple factual questions, information lookup, or tasks with fully explicit step-by-step instructions.

## The Workflow (5 Phases)

### Phase 1: Analyze

Parse the request and identify:
- **Goal:** What outcome does the user want?
- **Scope:** What system/files/components are involved?
- **Gaps:** What is NOT specified? (tech stack, file locations, edge cases, constraints)
- **Decisions:** What choices are implied that the user should make?

### Phase 2: Clarify

For each gap or decision point found, ask the user. Use structured questions for choices with clear options. Use free-form when open-ended.

**You MUST resolve ALL of these before proceeding:**
- Scope boundary: what exactly to touch, what NOT to touch
- Technical approach: any preferences or constraints
- Acceptance criteria: how to know it's done right
- Edge cases: what about X scenario?

**Stop condition:** You can confidently execute without guessing any significant decision point.

### Phase 3: Skill Check

ONLY after clarity is reached. Scan available skills. Ask: "Which skills apply to THIS clarified task?" Invoke them. Do NOT check skills before clarifying — the right skills depend on the clarified requirements.

### Phase 4: Present Plan

Synthesize everything into a clear, concise plan:
- What will be done (scope)
- How (approach, skills, tools)
- Which files/systems will be touched
- Expected outcome

Present to user for **explicit approval**. Do NOT start without it.

### Phase 5: Execute

Only after user says yes. Follow the approved plan. If new ambiguity emerges during execution, loop back to Phase 2.

## Red Flags — STOP and Clarify

| Thought | Reality |
|---------|---------|
| "I think this is what they mean" | You're guessing. Ask. |
| "There's only one way to do this" | The user might disagree. Confirm. |
| "I'll just start and figure it out" | Rework costs more than asking upfront. |
| "This is simple enough to skip" | Simple tasks hide hidden assumptions. |
| "I can check skills while analyzing" | Skills depend on clarified requirements. Clarify first. |
| "They probably want X" | Probably ≠ confirmed. Ask. |

**All of these mean: pause, go back to Phase 2, and ask the user.**

## Common Mistakes

| Mistake | Correct |
|---------|---------|
| Jumping straight to implementation | Run Phases 1-4 before writing any code |
| Checking skills before clarifying | Wrong skills if requirements change. Clarify first |
| Assuming scope without confirming | Ask: "Should I also handle X? Should I avoid Y?" |
| Announcing plan without asking for approval | End Phase 4 with an explicit request for go-ahead |
| Treating Phase 2 as optional | It's the core of this skill. Don't skip it |
| Clarifying only surface-level questions | Drill into scope, approach, constraints, acceptance |
