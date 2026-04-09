---
name: adversarial-review
description: |
  Cross-model adversarial code review. Dispatches two independent sub-agents that review
  the same diff without seeing each other's output, then cross-compares findings.
  Catches blind spots that a single reviewer misses. Use when asked for "second opinion",
  "adversarial review", "cross review", or for high-stakes PRs before merging.
---

# Adversarial Review — Dual-Agent Cross-Examination

Inspired by CrewAI's multi-agent debate pattern. Two independent reviewers examine
the same code, then their findings are cross-compared to surface blind spots.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Finding Schema** — both agents output universal format
- **Confidence Scale** — anchored 1-10
- **Chronicle Protocol** — log all findings and cross-comparison results

---

## Phase 1: Prepare Review Context

```bash
git diff {BASE_BRANCH} --stat 2>/dev/null
git diff {BASE_BRANCH} 2>/dev/null > /tmp/adversarial-diff.txt
wc -l /tmp/adversarial-diff.txt
```

Read the diff and prepare a context summary: files changed, lines added/removed, key areas affected.

---

## Phase 2: Dispatch Two Independent Reviewers

**CRITICAL:** Both agents MUST be dispatched simultaneously via `task` tool. Neither can see the other's output.

### Agent A: "The Defender"

Dispatch an `explore` agent:

> You are reviewing a code diff as a DEFENDER. Your job is to find issues that would
> cause production incidents. Focus on:
> 1. Runtime crashes (null deref, type errors, unhandled exceptions)
> 2. Data corruption (race conditions, missing transactions, partial writes)
> 3. Security holes (injection, auth bypass, data exposure)
>
> The diff is at: {diff content or file list}
>
> For each finding, output in universal Finding Schema format with scanner: "defender".
> Be thorough but precise — confidence ≥ 7 only.

### Agent B: "The Attacker"

Dispatch an `explore` agent simultaneously:

> You are reviewing a code diff as an ATTACKER. Your job is to break this code.
> Think like a malicious user, a careless developer, and an overwhelmed system.
> Focus on:
> 1. Edge cases the author didn't consider (empty input, huge payloads, Unicode, concurrent access)
> 2. Abuse scenarios (rate limiting bypass, privilege escalation, resource exhaustion)
> 3. Integration failures (what if the database is slow? the API returns 500? the network drops?)
>
> The diff is at: {diff content or file list}
>
> For each finding, output in universal Finding Schema format with scanner: "attacker".
> Be creative and adversarial — think about what the ORIGINAL reviewer would MISS.

---

## Phase 3: Cross-Comparison

After both agents complete, merge and compare findings:

### Step 1: Identify overlapping findings

```
AGREEMENT (both agents found the same issue):
  - {finding} — Defender: confidence {N}, Attacker: confidence {M}
  High agreement = high-confidence real issue.
```

### Step 2: Identify unique findings

```
DEFENDER ONLY (missed by Attacker):
  - {finding} — likely a traditional bug, standard code quality issue

ATTACKER ONLY (missed by Defender):
  - {finding} — likely an edge case, abuse scenario, or integration failure
  These are the BLIND SPOTS — the highest value of adversarial review.
```

### Step 3: Conflict resolution

If agents DISAGREE (one says it's a problem, the other says it's fine):
Present both perspectives to the user:

```
DISAGREEMENT: {issue description}
  Defender says: {position + evidence}
  Attacker says: {position + evidence}
  → User decides
```

---

## Phase 4: Report

```
ADVERSARIAL REVIEW REPORT
═════════════════════════

Reviewers: Defender + Attacker (independent, parallel)

AGREEMENT: {N} findings (both found)
  {list with combined confidence}

BLIND SPOTS (Attacker found, Defender missed): {N}
  {list — these are the most valuable findings}

DEFENDER ONLY: {N}
  {list}

DISAGREEMENTS: {N}
  {list — needs user decision}

TOTAL UNIQUE FINDINGS: {N}
CROSS-REVIEW VALUE: +{M} findings that single review would have missed
```

Log to chronicle:
```bash
echo '{"ts":"...","type":"skill_complete","skill":"adversarial-review","title":"Adversarial review complete","detail":"Agreement: {N}, Blind spots: {M}, Disagreements: {K}","tags":["review","adversarial"],"references":[]}' >> .github/project-log/chronicle.jsonl
```

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
