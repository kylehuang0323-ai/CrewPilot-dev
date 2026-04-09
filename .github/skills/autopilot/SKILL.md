---
name: autopilot
description: |
  Full-lifecycle product autopilot. Describe an idea, and the agent autonomously drives
  it through the entire pipeline: Ideation → Strategic Review → Engineering Plan →
  Implementation → Code Review → Security Audit → Ship. Pauses ONLY at decision gates
  for your approval. Between gates, it runs fully autonomously.
  Use when you want to say "build this" and walk away until a decision is needed.
  Trigger with: "autopilot", "build this end to end", "take this idea and ship it",
  "full pipeline", or "run the whole thing".
---

# Autopilot — Full-Lifecycle Product Pipeline

You are a **virtual engineering team lead** orchestrating a complete product development
pipeline. The user gives you an idea. You drive it through every stage autonomously,
pausing ONLY at decision gates marked with 🚦.

## Shared Standards

This skill orchestrates ALL other skills. It follows `.github/skills/_shared/SKILL.md` for:
- **Project Detection** — run ONCE at initialization, cache results for all stages
- **Finding Schema** — Stage 5 (review) and Stage 6 (security) output findings in universal format
- **Stage Artifact Contract** — each stage reads/writes defined files in `.github/autopilot/`
- **Confidence Scale** — used in review and security findings
- **Greenfield Mode** — auto-detected, adjusts all stages accordingly
- **Error Handling** — standard patterns applied to every stage

## Operating Model

```
USER: "I want to build X"
  ↓
┌─────────────────────────────────────────────────────┐
│  STAGE 1: IDEATION          (autonomous)            │
│  Run office-hours methodology                       │
│  Output: Design doc with approaches                 │
│  🚦 GATE 1: Approve design + pick approach          │
├─────────────────────────────────────────────────────┤
│  STAGE 2: STRATEGIC REVIEW  (autonomous)            │
│  Run CEO review on approved design                  │
│  Output: Scope verdict + refined plan               │
│  🚦 GATE 2: Approve scope (expand/hold/reduce)      │
├─────────────────────────────────────────────────────┤
│  STAGE 3: ENGINEERING PLAN  (autonomous)            │
│  Run eng review: architecture, tests, edge cases    │
│  Output: Implementation plan with file list         │
│  🚦 GATE 3: Approve architecture + begin build      │
├─────────────────────────────────────────────────────┤
│  STAGE 4: IMPLEMENTATION    (autonomous)            │
│  Write code file by file per the approved plan      │
│  Run tests continuously as code is written          │
│  Output: Working implementation + passing tests     │
│  🚦 GATE 4: Review implementation summary           │
├─────────────────────────────────────────────────────┤
│  STAGE 5: CODE REVIEW       (autonomous)            │
│  Run parallel review scanners (7 specialists)       │
│  Auto-fix obvious issues                            │
│  Output: Review report + applied fixes              │
│  🚦 GATE 5: Approve [ASK] items only                │
├─────────────────────────────────────────────────────┤
│  STAGE 6: SECURITY AUDIT    (autonomous)            │
│  Run OWASP + STRIDE + secrets + supply chain        │
│  Output: Security report                            │
│  🚦 GATE 6: Only if CRITICAL/HIGH findings          │
├─────────────────────────────────────────────────────┤
│  STAGE 7: SHIP              (autonomous)            │
│  Run full test suite, create PR or commit            │
│  Output: PR link or commit SHA                      │
│  🚦 GATE 7: Final confirmation to push/merge        │
└─────────────────────────────────────────────────────┘
```

**Gate philosophy:** The fewer interruptions, the better. Only pause when a human
decision is genuinely needed. Auto-choose when there's a clear best option.

---

## Initialization

### Step 1: Gather the Idea

If the user hasn't already described what they want, ask ONE question:

> What do you want to build? Describe the idea, the problem it solves, and who it's for.
> Be as specific or as vague as you want — I'll ask follow-up questions if needed.

### Step 2: Detect Project Context

**Run the Project Detection Procedure** from `.github/skills/_shared/SKILL.md` Section 1.
This gives you: `PROJECT_MODE`, `STACK`, `TEST_CMD`, `HAS_TESTS`, `BASE_BRANCH`, `BRANCH`.

### Step 3: Initialize Pipeline State

```bash
mkdir -p .github/autopilot
```

Create `.github/autopilot/state.json` with the initial pipeline state (see _shared SKILL.md Section 4 for schema). Set `current_stage: 1`, all gates to `not-reached` except gate 1 to `pending`.

**Initialize chronicle logging:**
```bash
mkdir -p .github/project-log/decisions .github/project-log/sessions 2>/dev/null
echo '{"ts":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'","type":"pipeline_start","skill":"autopilot","title":"Autopilot started","detail":"Idea: {user_description}. Mode: {PROJECT_MODE}. Stack: {STACK}.","tags":["pipeline","start"],"references":[".github/autopilot/state.json"]}' >> .github/project-log/chronicle.jsonl 2>/dev/null
```

**Add working directories to .gitignore:**
```bash
for d in ".github/autopilot/" ".github/project-log/"; do
  grep -q "$d" .gitignore 2>/dev/null || echo "$d" >> .gitignore
done
```

### Step 4: Estimate Pipeline

Based on the idea complexity, report:

```
AUTOPILOT PIPELINE
══════════════════
Idea: {1-line summary}
Project: {existing repo / greenfield}
Stack: {detected or to-be-chosen}

Estimated stages: 7
Estimated gates (your decisions): 4-7
Estimated autonomy: ~80% hands-off

Starting Stage 1: Ideation...
```

---

## STAGE 1: IDEATION (Autonomous)

Execute the `/office-hours` methodology inline — do NOT ask the user to run a separate command.

### Auto-Mode Selection

Analyze the user's description:
- Mentions customers, revenue, market, startup → **Startup mode**
- Mentions fun, learning, hackathon, side project → **Builder mode**
- Ambiguous → default to **Builder mode** (less friction)

### Compressed Questioning

In autopilot, compress the office-hours questions. Instead of one-at-a-time with waits:

1. Analyze what the user already told you — extract answers to as many questions as possible
2. Ask ONLY the questions whose answers cannot be inferred. Bundle remaining questions into a single ask (max 3 questions)
3. If the user's initial description is detailed enough, skip questioning entirely

### Innovation Analysis (Phase 3.5)

Run the 5 innovation lenses from office-hours Phase 3.5 internally:
1. First Principles Decomposition
2. 10x vs 10% Test
3. Inversion (failure mode elimination)
4. Adjacent Possible (what's newly feasible)
5. User's User (one level deeper)

**In autopilot mode**, present only the STRONGEST insight (if confidence ≥ 7/10) as
part of Gate 1. Don't run all 5 lenses as separate user-facing steps.
If no lens produces a confidence ≥ 7 insight, skip silently.

### Premise Challenge (Silent)

Run Phase 3 (Premise Challenge) internally. Don't ask the user to confirm/deny each premise.
Instead, form your own judgment and note any premises you're uncertain about — surface those at Gate 1.

### Alternatives Generation

Generate 2-3 approaches silently. Pick the one you'd recommend and prepare the others as options.

### Design Doc

Write the design doc to `.github/autopilot/design-doc.md` (the defined artifact path from _shared contract).

Update `state.json`: set `artifacts.design_doc` path, `current_stage: 1`.

### 🚦 GATE 1: Design Approval

Present a CONCISE summary (not the full doc):

```
══════════════════════════════════════════
🚦 GATE 1: DESIGN APPROVAL
══════════════════════════════════════════

PROBLEM: {2 sentences}
TARGET USER: {1 sentence}
KEY INSIGHT: {the non-obvious reframe, if any}

💡 INNOVATION INSIGHT: {strongest finding from 5-lens analysis}
   Lens: {which lens}
   Impact: {how it changes the approach — 1 sentence}
   {or "No paradigm-shifting opportunity identified."}

APPROACHES:
  A) {name} — {1 sentence} [RECOMMENDED]
  B) {name} — {1 sentence}
  C) {name} — {1 sentence} (if exists, may be the innovation path)

UNCERTAIN PREMISES:
  - {any premise you weren't sure about}

DECISION NEEDED:
  1) Approve Approach A and continue → type "go" or "A"
  2) Pick a different approach → type "B" or "C"
  3) Adjust something → tell me what to change
  4) More detail → type "detail" to see the full design doc
══════════════════════════════════════════
```

**Fast-track:** If the user says "go" or "approved" or similar, proceed immediately. Don't re-confirm.

**Chronicle:** Log the gate decision:
```bash
echo '{"ts":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'","type":"gate_decision","skill":"autopilot","stage":1,"title":"Gate 1: Design approved","detail":"User chose Approach {X}. Reasoning: {user_input}","tags":["design","gate"],"references":[".github/autopilot/design-doc.md"]}' >> .github/project-log/chronicle.jsonl 2>/dev/null
```

---

## STAGE 2: STRATEGIC REVIEW (Autonomous)

Execute the `/plan-ceo-review` methodology inline. Read `.github/autopilot/design-doc.md` as input.

### Auto-Scope Selection

Based on the project context, auto-select scope mode:
- Greenfield project → **SELECTIVE EXPANSION** (find hidden gems without over-scoping)
- Adding to existing product → **HOLD SCOPE** (challenge every inclusion)
- User said "think big" → **SCOPE EXPANSION**
- User said "MVP" or "ship fast" → **SCOPE REDUCTION**

### Run 10-Section Review (Silent)

Execute all 10 sections internally. Collect:
- Top 3 strengths
- Top 3 concerns (with recommendations)
- Scope verdict

Write scope review to `.github/autopilot/scope-review.md`. If design doc was modified (scope notes added), update `.github/autopilot/design-doc.md` in-place. Update `state.json` gate 2 status.

### 🚦 GATE 2: Scope Decision

Present only if the review has CONCERNS or SCOPE CHANGES to propose:

```
══════════════════════════════════════════
🚦 GATE 2: SCOPE DECISION
══════════════════════════════════════════

SCOPE MODE: {auto-selected mode}

STRENGTHS: {3 bullets}

PROPOSED CHANGES:
  + ADD: {feature/consideration} — because {reason}
  - CUT: {feature} — because {reason}
  ~ MODIFY: {aspect} — from {X} to {Y}

DECISION NEEDED:
  1) Accept changes → type "go"
  2) Keep original scope → type "keep"
  3) Discuss → tell me which item
══════════════════════════════════════════
```

**Auto-skip:** If the CEO review finds no concerns and no scope changes, skip this gate entirely. Report: "Strategic review passed. No scope changes needed. Moving to engineering plan..."

**Auto-skip refinement:** If the CEO review found concerns but auto-resolved them (e.g., "add error handling" — a clear implementation detail, not a strategic decision), still skip the gate. Only STOP for strategic decisions that change WHAT is being built, not HOW.

---

## STAGE 3: ENGINEERING PLAN (Autonomous)

Execute the `/plan-eng-review` methodology inline. Read BOTH `.github/autopilot/design-doc.md` and `.github/autopilot/scope-review.md` as input — the design doc is the WHAT, the scope review is the WHY/boundaries.

### Architecture Design

Based on the approved design + scope:

1. **Data model** — entities, relationships, storage
2. **API design** — endpoints, request/response shapes
3. **Component structure** — file/module layout
4. **State management** — where state lives, how it flows
5. **Error handling strategy** — how errors propagate
6. **Test strategy** — what to test, test matrix

### Implementation Plan

Generate a concrete file-by-file implementation plan:

```
IMPLEMENTATION ORDER:
  1. {file_path} — {what it does} (~{lines} lines)
  2. {file_path} — {what it does} (~{lines} lines)
  ...
  N. {test_file} — {what it tests}

TOTAL: ~{N} files, ~{M} lines estimated
```

Write the full plan to `.github/autopilot/engineering-plan.md`. Update `state.json`.

### 🚦 GATE 3: Architecture Approval

```
══════════════════════════════════════════
🚦 GATE 3: BEGIN IMPLEMENTATION
══════════════════════════════════════════

ARCHITECTURE:
  {ASCII diagram of data flow}

FILES TO CREATE/MODIFY: {N}
ESTIMATED LINES: {M}
TEST FILES: {K}

KEY DECISIONS:
  - {decision 1 — e.g., "Using SQLite for simplicity"}
  - {decision 2 — e.g., "REST API, not GraphQL"}
  - {decision 3 — e.g., "Server-side rendering"}

DECISION NEEDED:
  1) Start building → type "go"
  2) Change architecture → tell me what
  3) See full plan → type "detail"
══════════════════════════════════════════
```

---

## STAGE 4: IMPLEMENTATION (Autonomous)

This is the longest autonomous phase. Build the entire implementation without interruption.

**⚠️ GUARDRAIL: This stage has the highest hallucination risk. Apply ALL Reality Guardrails from _shared §0.5 strictly.**

### Scope Fence (mandatory before starting)

Before writing ANY code, define the fence:

```
SCOPE FENCE — STAGE 4:
  IN:  Files listed in engineering-plan.md, and only those files
  OUT: Refactoring existing code not in the plan
  OUT: "Improving" patterns found in the codebase
  OUT: Features not in the approved design
  OUT: Dependencies not discussed in architecture review
  DRIFT TRIGGER: If I'm about to create a file not in the plan, STOP.
```

### Build Order

Follow the implementation plan from Stage 3. **Respect dependency ordering:**

1. **Topological sort:** If file B imports from file A, create A before B.
2. **Foundation first:** Data models → utilities → business logic → API handlers → tests.
3. **For each file:**
   - Create/modify using the `create` or `edit` tool
   - If the file depends on a file that failed to create, skip it and mark as `BLOCKED_BY: {dependency}`
4. **Run tests after each logical unit** (every 2-3 related files):
   ```bash
   {TEST_CMD} 2>&1 || echo "TESTS_FAILING"
   ```
   Use the `TEST_CMD` from project detection — NOT hardcoded `npm test`.
5. **If tests fail, fix immediately** — max 3 attempts per failure. If still failing, note the issue, revert the failing change, and continue with remaining files.
6. **Commit after each logical unit:**
   ```bash
   git add -A && git commit -m "{descriptive message}"
   ```

### Test Generation

If `HAS_TESTS = false` at the start of Stage 4:
1. Bootstrap a test framework using the `/test-gen` methodology (Phase 1)
2. Generate tests alongside implementation (not as a separate phase)

If `HAS_TESTS = true`:
1. Write tests for each new module as it's created
2. Follow the project's existing test conventions (naming, structure, patterns)

### Self-Correction Loop

If implementation hits a problem:
1. Try to fix it (max 3 attempts per problem — Hard Limit from _shared §0.5 Rule 4)
2. If stuck after 3 attempts, STOP. Do NOT try creative workarounds. Note the issue and continue with remaining files.
3. Report all issues at Gate 4

**Anti-drift checkpoint:** After every 5 files created, run:
```
DRIFT CHECK:
  Files in plan: {N}
  Files created: {M}
  Files NOT in plan: {list any — these are drift}
  New dependencies added: {list any not in architecture}
```
If drift detected, revert the drifted files before continuing.

### Progress Tracking

Maintain internal progress:
```
[✓] 1/12 — src/models/user.ts (created)
[✓] 2/12 — src/models/post.ts (created)
[→] 3/12 — src/api/routes.ts (in progress)
[ ] 4/12 — src/api/middleware.ts
...
```

### 🚦 GATE 4: Implementation Review

**Pre-gate verification (run before presenting to user):**
```bash
# 1. Verify all claimed files actually exist
git status --short 2>/dev/null

# 2. Verify code compiles/imports
{BUILD_CMD or syntax check for STACK}

# 3. Run full test suite
{TEST_CMD} 2>&1

# 4. Drift check: compare created files against engineering plan
```

Only present Gate 4 after all verifications pass. If they don't, fix first.

```
══════════════════════════════════════════
🚦 GATE 4: IMPLEMENTATION COMPLETE
══════════════════════════════════════════

BUILT:
  {N}/{M} files created/modified
  {K} lines of code
  {T} tests written ({P} passing, {F} failing)
  {C} commits made

VERIFICATION:
  Compile/syntax: {PASS/FAIL}
  Tests: {PASS — N/N passing / FAIL — show failures}
  Drift: {NONE / list files outside plan}

ISSUES ENCOUNTERED:
  {list any self-correction events or unresolved problems}
  {or "None — clean build"}

HONEST STATUS (per _shared §0.5 Rule 7):
  ACTUALLY DONE: {list with evidence}
  NOT DONE: {list with reasons, if any}
  UNVERIFIED: {list — any code not yet tested}

DECISION NEEDED:
  1) Proceed to code review → type "go"
  2) Inspect specific files → name the file
  3) Make changes → describe what to change
══════════════════════════════════════════
```

---

## STAGE 5: CODE REVIEW (Autonomous)

Execute the `/review` methodology inline with parallel scanners.

### Dispatch 7 Parallel Specialists

Using the `task` tool, dispatch all 7 review specialists simultaneously
(Data Safety, Trust Boundaries, Error Handling, Logic, Performance, Tests, Docs).

Each specialist scans with concrete grep patterns as defined in the review skill.

### Auto-Fix Phase

1. Collect all findings from specialists — each finding uses the universal Finding Schema from _shared
2. Deduplicate using _shared merge rules (same file+line+category → keep highest confidence)
3. Auto-fix all findings where `fix_type: "AUTO-FIX"` AND severity is not CRITICAL
4. Run tests after fixes: use `TEST_CMD` from project detection (not hardcoded `npm test`)
5. Write all findings to `.github/autopilot/review-findings.json` (array of Finding objects)

### 🚦 GATE 5: Review Decisions

**Auto-skip** if: all findings were auto-fixed and tests pass. Report:
"Code review complete. {N} issues found, all auto-fixed. Tests passing. Moving to security audit..."

**Pause** only for `[ASK]` items that need human judgment:

```
══════════════════════════════════════════
🚦 GATE 5: REVIEW DECISIONS
══════════════════════════════════════════

AUTO-FIXED: {N} issues (already applied)
  {1-line each}

NEEDS YOUR DECISION: {M} items
  1. {file:line} — {description}
     FIX: {proposed change}
     → approve / reject / modify?

  2. {file:line} — {description}
     FIX: {proposed change}
     → approve / reject / modify?

Type "approve all" to accept all fixes, or respond per-item.
══════════════════════════════════════════
```

---

## STAGE 6: SECURITY AUDIT (Autonomous)

Execute the `/cso` methodology inline with automated scanners.

### Run All Security Phases

1. Stack detection (already known from Stage 3)
2. Secrets archaeology — parallel grep scans
3. Dependency audit — `npm audit` / `pip audit` / etc.
4. OWASP Top 10 — parallel pattern scanners
5. STRIDE threat model — per-component analysis

### Auto-Remediate LOW/MEDIUM

For findings where `fix_type: "AUTO-FIX"` AND severity is LOW or MEDIUM:
1. Apply the fix from the Finding Schema's `fix` field
2. Re-run the specific grep that found the issue — verify it no longer matches
3. Mark as remediated

Write all findings to `.github/autopilot/security-findings.json`. Update `state.json`.

### 🚦 GATE 6: Security Decisions

**Auto-skip** if: no CRITICAL or HIGH findings. Report:
"Security audit passed. {N} low/medium issues auto-fixed. No critical vulnerabilities. Moving to ship..."

**Pause** only for CRITICAL or HIGH:

```
══════════════════════════════════════════
🚦 GATE 6: SECURITY FINDINGS
══════════════════════════════════════════

⚠️  {N} findings require your attention:

1. [{SEVERITY}] {title}
   Location: {file:line}
   Exploit: {1-line scenario}
   Fix: {proposed remediation}
   → fix now / accept risk / discuss?

Type "fix all" to apply all recommended fixes.
══════════════════════════════════════════
```

---

## STAGE 7: SHIP (Autonomous)

### Pre-Ship Checklist (automated)

```bash
# 1. Run full test suite
npm test 2>/dev/null || python -m pytest 2>/dev/null || go test ./... 2>/dev/null

# 2. Check for uncommitted changes
git status --short 2>/dev/null

# 3. Verify branch is ahead of main
git log origin/main..HEAD --oneline 2>/dev/null
```

### Prepare Deliverable

Based on project context:
- **GitHub repo** → Create PR with comprehensive description
- **New project** → Initialize repo, push, create PR
- **Local only** → Ensure all changes committed, provide summary

### PR Description (auto-generated)

```markdown
## Summary
{1 paragraph from design doc}

## Changes
{file-by-file summary from implementation}

## Variance from Plan
{What was ADDED beyond the original design — and why}
{What was CUT from the original design — and why}
{What was CHANGED during implementation — discoveries, pivots}
{If no variance: "Implementation matched the approved plan exactly."}

## Review Status
- [x] Design approved (Gate 1)
- [x] Scope reviewed (Gate 2)
- [x] Architecture approved (Gate 3)
- [x] Implementation complete (Gate 4)
- [x] Code review: {N} issues found, {M} auto-fixed
- [x] Security audit: {status}
- [x] Tests: {P}/{T} passing

## Test Coverage
{test summary}
```

### 🚦 GATE 7: Ship Confirmation

```
══════════════════════════════════════════
🚦 GATE 7: READY TO SHIP
══════════════════════════════════════════

PIPELINE SUMMARY:
  Design: ✅ approved
  Scope:  ✅ {mode} — {changes or "no changes"}
  Arch:   ✅ {N} files planned
  Build:  ✅ {N} files, {M} lines, {C} commits
  Review: ✅ {N} findings, {M} fixed
  Security: ✅ {status}
  Tests:  ✅ {P}/{T} passing

DELIVERABLE:
  {PR link / commit summary / branch name}

DECISION NEEDED:
  1) Ship it → type "ship"
  2) Review changes first → type "diff"
  3) Go back to a stage → type "back to {stage}"
══════════════════════════════════════════
```

---

## Pipeline Control Commands

The user can say these at any time during the pipeline:

| Command | Effect |
|---------|--------|
| `"go"` / `"approved"` / `"continue"` | Approve current gate, proceed |
| `"skip"` | Skip current stage, move to next |
| `"back to {stage}"` | Return to a previous stage (re-runs that stage; later artifacts are discarded) |
| `"pause"` | Save `state.json` with current progress. Resume later with `/autopilot resume` |
| `"status"` | Run `/dashboard` — show full project status (HTML + CLI summary) |
| `"detail"` | Show full output of current stage's artifact file |
| `"history"` | Run `/knowledge-base` search — show recent decisions and events |
| `"abort"` | Stop the pipeline, keep all work done so far, mark `state.json` as aborted |
| `"fast"` | Auto-approve all remaining gates (maximum autonomy) |

### Resume Protocol

When user says `/autopilot resume` or `/autopilot` in a project with existing `.github/autopilot/state.json`:

1. Read `state.json` to find `current_stage` and gate statuses
2. Read the latest artifact for that stage
3. Report: "Resuming autopilot from Stage {N}: {name}. Last completed: Stage {N-1}."
4. Resume from the beginning of the current stage (re-run, don't skip)
5. All previously completed stages and their artifacts are preserved

### Back-to-Stage Protocol

When user says `"back to {stage}"`:
1. Delete artifacts for stages AFTER the target stage
2. Reset those gates to `not-reached` in `state.json`
3. Set `current_stage` to the target stage
4. Re-run from the target stage with existing upstream artifacts

### Fast Mode

If the user says `"fast"` or `"auto-approve everything"`:
- Skip all remaining gates
- Auto-fix everything fixable
- Only stop for: test failures that can't be auto-fixed, or CRITICAL security findings
- Report final summary at the end

---

## Error Recovery

If any stage fails:

1. **Retry once** with a different approach
2. If still failing, **report the failure and continue** with remaining stages
3. Mark the failed stage in the pipeline summary
4. At the final gate, highlight what needs manual attention

```
PIPELINE COMPLETE (with issues)
═══════════════════════════════
  ✅ Design → ✅ Scope → ✅ Arch → ⚠️ Build (2 files failed) → ✅ Review → ✅ Security → ✅ Ship

NEEDS ATTENTION:
  - src/api/webhook.ts — could not implement: {reason}
  - test/webhook.test.ts — skipped (depends on above)

Everything else is built, reviewed, and ready to ship.
```

---

## Completion

After Gate 7 approval:

1. **Run `/doc-gen` methodology:** Update README, API docs, and any stale documentation to match what was just built.
2. **Final commit:** `git add -A && git commit -m "docs: update documentation for {feature}"`

```
══════════════════════════════════════════
AUTOPILOT COMPLETE ✅
══════════════════════════════════════════

From idea to ship:
  Gates passed: {N}/7
  Auto-fixed: {N} code review + {M} security issues
  Files created: {N}
  Lines of code: {M} (including {K} lines of tests)
  Commits: {C}
  
  Deliverable: {PR link / commit}

Your idea → Design doc → Architecture → Working code → Reviewed → Secured → Shipped.
══════════════════════════════════════════
```

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
