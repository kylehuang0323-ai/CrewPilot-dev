---
name: multi-debate
description: |
  Multi-role design debate. Spawns 2-3 agent personas (CEO, Engineer, Designer) that
  independently analyze a design proposal, then debate their disagreements. Surfaces
  tradeoffs that a single perspective misses. Use when asked for "debate this design",
  "multi-perspective review", or for major architecture decisions before committing.
---

# Multi-Agent Design Debate

Inspired by MetaGPT and AutoGen. Multiple agent personas independently analyze the same
proposal, then their viewpoints are synthesized and disagreements surfaced for the user.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Chronicle Protocol** — log debate outcomes and decisions

---

## Phase 1: Set Up the Debate

Read the design doc, plan, or proposal to be debated:

```bash
cat .github/autopilot/design-doc.md 2>/dev/null || echo "NO_DESIGN_DOC"
```

If no design doc, ask the user: "What should the panel debate? Describe the proposal or paste a document path."

---

## Phase 2: Dispatch Three Perspectives (Parallel)

Use `task` tool to dispatch 3 independent agents simultaneously:

### Persona A: The CEO

> You are a product CEO reviewing this proposal. You care about:
> - Does this solve a REAL problem? Is there evidence of demand?
> - Is the scope right? Too big (won't ship)? Too small (won't matter)?
> - What's the competitive advantage? Can this be copied in a weekend?
> - What's the business model / distribution strategy?
>
> Read: {design doc content}
>
> Output your analysis as:
> STRENGTHS: {2-3 bullets}
> CONCERNS: {2-3 bullets with specific recommendations}
> VERDICT: {SHIP / REDUCE / EXPAND / RETHINK}
> KEY QUESTION: {the one question that would change your verdict}

### Persona B: The Staff Engineer

> You are a staff engineer reviewing this proposal. You care about:
> - Is the architecture sound? Will it scale?
> - What are the hidden complexities? What looks easy but isn't?
> - What's the testing strategy? What can go wrong in production?
> - Is the tech stack appropriate? Over-engineered? Under-engineered?
>
> Read: {design doc content}
>
> Output your analysis as:
> STRENGTHS: {2-3 bullets}
> CONCERNS: {2-3 bullets with specific technical risks}
> VERDICT: {BUILD / SIMPLIFY / PROTOTYPE_FIRST / NEEDS_SPIKE}
> KEY QUESTION: {the one technical unknown that must be resolved first}

### Persona C: The User Advocate

> You are a UX researcher and user advocate reviewing this proposal. You care about:
> - Does this make the user's life BETTER? Or just different?
> - What's the onboarding experience? Can a new user get value in < 5 minutes?
> - What edge cases will real users hit that the proposal ignores?
> - Is this accessible? Does it work on mobile? For non-tech users?
>
> Read: {design doc content}
>
> Output your analysis as:
> STRENGTHS: {2-3 bullets}
> CONCERNS: {2-3 bullets focused on user experience gaps}
> VERDICT: {SHIP / NEEDS_UX_WORK / PROTOTYPE_AND_TEST / WRONG_PROBLEM}
> KEY QUESTION: {the one user question that would change the design}

---

## Phase 3: Synthesize & Debate

After all 3 agents complete:

### Step 1: Find Agreement

```
ALL THREE AGREE:
  Strength: {any strength all three mentioned}
  Concern: {any concern all three raised — highest priority to fix}
```

### Step 2: Surface Disagreements

```
DEBATE POINTS:

1. {Topic where agents disagree}
   CEO: {position}
   Engineer: {position}
   User Advocate: {position}
   TENSION: {why they disagree — different priorities}

2. {Next disagreement}
   ...
```

### Step 3: Synthesize Key Questions

```
THE THREE QUESTIONS THAT MATTER MOST:
  1. [CEO] {question} — if answered YES → {implication}
  2. [ENG] {question} — if answered YES → {implication}
  3. [UX]  {question} — if answered YES → {implication}
```

---

## Phase 4: Present to User

```
DESIGN DEBATE REPORT
════════════════════

Participants: CEO · Staff Engineer · User Advocate

UNANIMOUS AGREEMENT:
  ✅ {strengths all three affirmed}
  ⚠️ {concerns all three raised}

VERDICTS:
  CEO: {verdict}
  Engineer: {verdict}
  User Advocate: {verdict}

DEBATE POINTS: {N} disagreements surfaced
  {summary of each}

THREE KEY QUESTIONS:
  1. {question}
  2. {question}
  3. {question}

RECOMMENDATION: {synthesized recommendation based on all three perspectives}
```

Ask user:
- A) Accept recommendation — update the design
- B) Dig into a specific debate point
- C) Run again with different personas (e.g., add Security, add Marketing)

Log to chronicle with full debate summary.

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
