---
name: knowledge-base
description: |
  Project knowledge base and chronicle system. Records all development events, decisions,
  conversations, findings, and learnings into a structured log (chronicle.jsonl) and a
  human-readable knowledge base (KNOWLEDGE.md). Provides search, summary, and context
  recovery for future sessions. Use when asked to "record this", "what did we decide",
  "show history", "search decisions", or "knowledge base".
---

# Knowledge Base & Chronicle

You manage the project's **institutional memory**. Every decision, finding, conversation,
and learning is recorded so that future sessions (and future developers) can understand
WHY things were done, not just WHAT was done.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Project Detection** — detect PROJECT_MODE at startup

---

## Architecture

```
.github/project-log/
├── chronicle.jsonl          ← append-only event log (machine-readable)
├── KNOWLEDGE.md             ← human-readable knowledge base (generated from chronicle)
├── decisions/               ← one markdown file per major decision
│   ├── 001-approach-a.md
│   ├── 002-sqlite-over-pg.md
│   └── ...
└── sessions/                ← one file per session summary
    ├── 2026-04-09-session-1.md
    └── ...
```

---

## Chronicle Format (chronicle.jsonl)

Each line is one JSON event:

```json
{
  "ts": "2026-04-09T14:32:00Z",
  "type": "gate_decision",
  "stage": 1,
  "skill": "autopilot",
  "title": "Design approved — Approach A",
  "detail": "User chose Approach A (Calendar webhook) over B (polling). Reason: real-time updates, lower latency.",
  "context": { "gate": 1, "approach": "A", "alternatives_considered": ["B: polling", "C: hybrid"] },
  "tags": ["design", "architecture", "decision"],
  "references": [".github/autopilot/design-doc.md"]
}
```

### Event Types

| type | When logged | What's recorded |
|------|-------------|-----------------|
| `pipeline_start` | Autopilot begins | Idea description, project mode, stack |
| `skill_invoke` | Any skill starts | Skill name, trigger (user/auto), context |
| `skill_complete` | Any skill finishes | Outcome, duration, findings count |
| `gate_decision` | User approves/rejects at gate | Decision, reasoning, alternatives |
| `innovation_insight` | Phase 3.5 produces insight | Lens, insight text, accepted/deferred |
| `file_created` | Implementation creates file | Path, lines, purpose |
| `file_modified` | Review/fix modifies file | Path, change description, reason |
| `finding_discovered` | Scanner finds issue | Finding schema fields (severity, file, line) |
| `finding_fixed` | Auto-fix or manual fix applied | Finding ID, fix description |
| `test_result` | Test suite runs | Pass/fail count, duration, failures |
| `user_input` | User provides direction | Question asked, answer given |
| `error` | Something fails | Error message, context, recovery action |
| `learning` | Operational discovery | What was learned, confidence, impact |
| `session_start` | New CLI session begins | Branch, project, previous session summary |
| `session_end` | Session concludes | Duration, skills run, outcomes |

---

## Phase 1: Initialize

```bash
mkdir -p .github/project-log/decisions .github/project-log/sessions
```

If `chronicle.jsonl` already exists, read the last 10 entries for context:

```bash
tail -10 .github/project-log/chronicle.jsonl 2>/dev/null
```

If empty/missing, this is the first session — initialize:

```bash
echo '{"ts":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'","type":"session_start","skill":"knowledge-base","title":"Knowledge base initialized","detail":"First session. Project log created.","tags":["init"],"references":[]}' >> .github/project-log/chronicle.jsonl
```

---

## Phase 2: Log Entry API

Other skills append to the chronicle using this procedure. The knowledge-base skill
defines the format; other skills write to it.

### How to log (for ALL skills)

Any skill that makes a decision, discovers something, or creates an artifact SHOULD
append a chronicle entry:

```bash
echo '{"ts":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'","type":"TYPE","skill":"SKILL_NAME","title":"SHORT_TITLE","detail":"FULL_DETAIL","tags":["tag1","tag2"],"references":["file_path"]}' >> .github/project-log/chronicle.jsonl 2>/dev/null
```

**What to log (mandatory):**
- Every gate decision (autopilot)
- Every skill invocation and completion
- Every innovation insight (accepted or deferred)
- Every auto-fix applied
- Every user decision / direction change
- Every error and recovery

**What NOT to log:**
- Individual grep results (too noisy)
- Internal processing steps
- Transient state (retries, intermediate calculations)

---

## Phase 3: Decision Records

For MAJOR decisions (gate approvals, architecture choices, scope changes), create a
dedicated decision record:

```bash
_NUM=$(ls .github/project-log/decisions/ 2>/dev/null | wc -l | tr -d ' ')
_NUM=$(printf "%03d" $((_NUM + 1)))
```

Write to `.github/project-log/decisions/{NUM}-{slug}.md`:

```markdown
# Decision {NUM}: {Title}

**Date:** {YYYY-MM-DD}
**Status:** accepted
**Stage:** {pipeline stage or skill name}

## Context
{What situation led to this decision?}

## Options Considered
1. **{Option A}** — {pros/cons}
2. **{Option B}** — {pros/cons}
3. **{Option C}** — {pros/cons}

## Decision
{Which option was chosen and why}

## Consequences
- {What changes as a result}
- {What risks are accepted}
- {What becomes easier/harder}

## References
- {link to design doc, plan, or code}
```

---

## Phase 4: Generate KNOWLEDGE.md

Transform the raw chronicle.jsonl into a human-readable knowledge base.
Regenerate on demand (not auto — could be stale):

```bash
cat .github/project-log/chronicle.jsonl 2>/dev/null | wc -l
```

### Structure of KNOWLEDGE.md

```markdown
# Project Knowledge Base

Auto-generated from chronicle.jsonl on {date}. {N} events recorded across {M} sessions.

## Project Summary
{1 paragraph: what this project is, current status, key numbers}

## Key Decisions
{table: decision number, date, title, outcome — links to decision records}

| # | Date | Decision | Outcome |
|---|------|----------|---------|
| 001 | 2026-04-09 | Design approach | Approach A: Calendar webhook |
| 002 | 2026-04-09 | Database choice | SQLite for simplicity |

## Innovation Insights
{All innovation lens findings, accepted or deferred}

## Architecture Notes
{Extracted from eng review + gate 3 decisions}

## Findings History
{Summary: N findings discovered, M fixed, K open}

## Learnings
{Operational discoveries that apply to future work}

## Session History
{Table: date, duration, skills run, key outcomes}

## Open Questions
{Extracted from design docs and review reports — unresolved items}
```

---

## Phase 5: Search & Query

The user can search the knowledge base:

### By keyword
```bash
grep -i "{keyword}" .github/project-log/chronicle.jsonl 2>/dev/null | tail -20
```

### By type
```bash
grep '"type":"decision"' .github/project-log/chronicle.jsonl 2>/dev/null
grep '"type":"finding_discovered"' .github/project-log/chronicle.jsonl 2>/dev/null
```

### By tag
```bash
grep '"tags":.*"architecture"' .github/project-log/chronicle.jsonl 2>/dev/null
```

### By date range
```bash
grep '"ts":"2026-04-09' .github/project-log/chronicle.jsonl 2>/dev/null
```

Present results as a formatted timeline, not raw JSON.

---

## Phase 6: Session Summary

At the end of each session (or when user asks), generate a session summary:

```bash
_SESSION_FILE=".github/project-log/sessions/$(date +%Y-%m-%d)-session-$(ls .github/project-log/sessions/ 2>/dev/null | wc -l | tr -d ' ').md"
```

```markdown
# Session Summary — {date}

**Duration:** ~{minutes} minutes
**Branch:** {branch}
**Skills used:** {list}

## What happened
{3-5 bullet narrative of the session}

## Decisions made
{list with references to decision records}

## Files changed
{list with line counts}

## Open items
{anything unfinished or flagged for next session}

## Next steps
{recommended actions for next session}
```

---

## Integration: How Other Skills Write to the Chronicle

Add this instruction to `_shared/SKILL.md` so ALL skills auto-log:

**At skill start:** Log `skill_invoke` event.
**At each gate decision:** Log `gate_decision` event.
**At each finding:** Log `finding_discovered` event.
**At each fix:** Log `finding_fixed` event.
**At skill end:** Log `skill_complete` event.

The chronicle becomes the single source of truth that `/dashboard` reads and
`/knowledge-base` transforms into human-readable documentation.

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
