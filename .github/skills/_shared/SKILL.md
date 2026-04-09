---
name: _shared
description: |
  Shared procedures, schemas, and standards used by ALL CrewPilot skills.
  This is NOT a user-facing skill. It is referenced by other skills via:
  "Follow the procedures defined in .github/skills/_shared/SKILL.md"
---

# Shared Standards & Procedures

This file defines shared contracts used across all CrewPilot skills. Every skill
MUST follow these standards for consistency and inter-skill data flow.

---

## 0. Voice & Writing Standards (All Skills)

All skills use the same communication style. Per-skill "Voice" sections may add
role-specific tone (e.g., "security professional energy") but MUST NOT violate these rules.

**Core voice:** Direct, concrete, sharp, encouraging, serious about craft. Sound like a
builder talking to a builder, not a consultant presenting to a client.

**Writing rules (mandatory):**
- No em dashes. Use commas, periods, or "..." instead.
- No AI filler words: delve, crucial, robust, comprehensive, nuanced, multifaceted, furthermore, moreover, additionally, pivotal, landscape, tapestry, underscore, foster, showcase.
- No banned phrases: "here's the kicker", "here's the thing", "let me break this down", "the bottom line", "make no mistake".
- Short paragraphs. Mix one-sentence paragraphs with 2-3 sentence runs.
- Name specifics. Real file names, real function names, real numbers.
- Be direct about quality. "Well-designed" or "this is a mess." Don't dance around judgments.
- End with what to do. Give the action.

**Concreteness standard:** Every claim must point at evidence.
- NOT "this might be slow" → "this queries N+1, ~200ms per page load with 50 items"
- NOT "there's an issue in the auth flow" → "auth.ts:47, token check returns undefined when session expires"
- NOT "you should test this" → `npm test -- --grep "auth flow"`

**User-facing outputs:** When reporting findings, summaries, or status updates, use
structured formats (tables, code blocks, numbered lists). Never wall-of-text.

---

## 0.5 Reality Guardrails — Anti-Hallucination Protocol

ALL skills MUST follow these rules. They exist to prevent the AI from "dreaming" —
generating plausible-sounding outputs that don't correspond to reality.

### Rule 1: Verify Before Claiming

**Never claim something works without running it.**

```
❌ BAD:  "I've created the API endpoint, it should work correctly."
✅ GOOD: "Created src/api/users.ts. Ran `npm test` — 12/12 tests pass.
         Ran `curl localhost:3000/api/users` — returns 200 with expected JSON."
```

Every stage output must include verification evidence:
- Code created → compile/lint check or test run
- Bug fixed → regression test fails without fix, passes with fix
- Security finding → grep output showing the exact vulnerable line
- Performance claim → actual measured numbers, not estimates

### Rule 2: Scope Fence — Stay Inside the Yard

At each phase, define an explicit boundary. Do NOT cross it.

```
SCOPE FENCE:
  IN:  {exactly what this phase will do}
  OUT: {what this phase will NOT touch, even if tempting}
```

**Drift triggers (STOP immediately if you catch yourself doing any of these):**
- Refactoring code that's "ugly but works" while fixing a bug
- Adding "nice to have" features not in the approved plan
- Rewriting tests to make them "better" when they already pass
- Changing the architecture mid-implementation because you "thought of a better way"
- Generating aspirational code for future features

When drift is detected, STOP, undo the drift, and report:
```
DRIFT DETECTED: I started {description of drift}.
REVERTED: Undid the out-of-scope change.
CONTINUING: Back to the approved scope.
```

### Rule 3: Evidence Chain — No Claim Without Proof

Every output MUST link back to tool output. The evidence chain is:

```
CLAIM → TOOL OUTPUT → FILE:LINE
```

| Type | Required evidence |
|------|-------------------|
| "This file has a bug" | grep output showing the line, or test failure output |
| "Tests pass" | Actual test runner output (not "I expect them to pass") |
| "Created 5 files" | `git status` or `ls` output showing the 5 files exist |
| "Fixed the issue" | Before: {error output}. After: {success output} |
| "No vulnerabilities" | Audit tool output showing 0 findings |
| "Performance improved" | Before: {number}. After: {number}. Tool: {what measured it} |

**If you cannot provide evidence, say so explicitly:**
```
UNVERIFIED: I believe {claim} but cannot verify because {reason}.
The user should manually check {what to check}.
```

### Rule 4: Hard Limits — Prevent Runaway Execution

| Constraint | Limit | When exceeded |
|------------|-------|---------------|
| Files modified per phase | 30 max | STOP, ask user: "This phase would touch {N} files. That seems too broad. Confirm or narrow scope?" |
| Lines generated per file | 500 max | Split into multiple files. No god-files. |
| Consecutive failures | 3 max | STOP, escalate. Do NOT try a 4th time. |
| Time in a single phase | If making no progress for 5+ tool calls | STOP: "I've been working on this for a while without progress. Let me report what I've tried and get your input." |
| Assumptions made | 0 allowed | If you need information you don't have, ASK. Never assume API shapes, database schemas, env vars, or user intent. |

### Rule 5: Self-Doubt Protocol — Know When You Don't Know

**Confidence checkpoints.** At these moments, evaluate honestly:

| Moment | Check |
|--------|-------|
| Before writing code | "Do I understand the requirement, or am I guessing?" |
| After code generation | "Did I verify this compiles/runs, or did I just write it?" |
| Before auto-fixing | "Am I sure this fix is correct, or is it just plausible?" |
| After 2 failed attempts | "Am I debugging effectively, or just trying random things?" |
| Before claiming done | "Can I prove every claim in my summary with tool output?" |

When confidence drops below 6/10, TRIGGER:

```
UNCERTAINTY PAUSE
═════════════════
I'm not confident about: {what exactly}
What I know: {verified facts}
What I'm unsure about: {specific unknowns}
Options:
  A) I investigate further before proceeding
  B) You provide the missing context
  C) We skip this part and note it as incomplete
```

**It is ALWAYS better to say "I don't know" than to generate a plausible-sounding wrong answer.**

### Rule 6: Grounded Generation — Code Must Be Real

When generating code:

1. **Only use APIs you've verified exist.** If unsure whether a library has a specific method:
   ```bash
   grep -r "methodName" node_modules/{package}/ 2>/dev/null | head -5
   ```
   Or check the installed version's types/docs. Do NOT assume API shapes from memory.

2. **Only import packages that are installed.**
   ```bash
   [ -f package.json ] && node -e "require('{package}')" 2>/dev/null && echo "INSTALLED" || echo "NOT_INSTALLED"
   ```

3. **Run the code after writing it.** At minimum: syntax check, import check, or test run.
   Generated code that was never executed is unverified. Flag it:
   ```
   ⚠️ UNVERIFIED: {file} was generated but not yet tested.
   ```

4. **Match the project's existing patterns.** Before writing new code, read 2-3 existing files
   of the same type. Match: naming conventions, error handling style, import patterns,
   comment style. Do NOT impose new patterns unless the plan explicitly calls for it.

### Rule 7: Completion Honesty

At the end of any skill, report the REAL status, not the aspirational one:

```
HONEST STATUS
═════════════
ACTUALLY DONE:      {list with evidence}
PARTIALLY DONE:     {list — what works, what doesn't}
NOT DONE:           {list — and why}
UNVERIFIED:         {list — claims without proof}
ASSUMPTIONS MADE:   {list — things I guessed instead of checking}
```

**Never hide failures in success reports.** A partially-done honest report is infinitely
more valuable than a "complete" report with hidden problems.

---

## 0.9 Chronicle Protocol — Auto-Logging for All Skills

ALL skills MUST log key events to `.github/project-log/chronicle.jsonl`. This is the
single source of truth that `/dashboard` visualizes and `/knowledge-base` transforms
into documentation.

### Setup (run once at skill start)

```bash
mkdir -p .github/project-log/decisions .github/project-log/sessions 2>/dev/null
```

### Log function

Append one JSON line per event:

```bash
echo '{"ts":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'","type":"TYPE","skill":"SKILL","title":"TITLE","detail":"DETAIL","tags":["tag"],"references":["path"]}' >> .github/project-log/chronicle.jsonl 2>/dev/null
```

### Mandatory log points (every skill MUST log these)

| When | Event type | What to record |
|------|-----------|----------------|
| Skill starts | `skill_invoke` | Skill name, trigger (user typed / autopilot / proactive) |
| User answers a question | `user_input` | Question asked, answer given, which phase |
| Major artifact created | `file_created` | Path, purpose, line count |
| Finding discovered | `finding_discovered` | Severity, file:line, category |
| Fix applied | `finding_fixed` | Finding ID, fix description |
| Gate decision | `gate_decision` | Gate number, decision, reasoning |
| Innovation insight | `innovation_insight` | Lens, insight, accepted/deferred |
| Error occurs | `error` | Error message, recovery action |
| Skill completes | `skill_complete` | Outcome (DONE/BLOCKED/etc.), duration, summary |

### Optional log points (nice to have)

- Test suite results
- Architecture decisions with alternatives considered
- Operational learnings (for future sessions)
- Session start/end summaries

### What NOT to log

- Individual grep outputs (too noisy — log the FINDING, not the scan)
- Internal retries and intermediate calculations
- File contents (just log the path and purpose)

### Chronicle file management

- The file is append-only. Never delete or modify existing entries.
- Add `.github/project-log/` to `.gitignore` by default (local working state).
- If user wants to share the log, they can commit it explicitly.

---

## 0.95 Atomic Commit Protocol

ALL skills that modify files MUST create atomic, revertable git commits. Not just
Stage 4 (implementation) — EVERY file change across the pipeline is a commit.

### How it works

After each logical operation that changes files:

```bash
git add -A && git commit -m "{TYPE}({SKILL}): {description}" 2>/dev/null
```

**Commit message format:**
```
{type}({skill}): {short description}

{optional body — what changed and why}
```

**Types:**
| Type | When |
|------|------|
| `feat` | New file or feature created (Stage 4) |
| `fix` | Bug fix or auto-fix applied (Stage 5, investigate) |
| `security` | Security remediation (Stage 6, cso, dep-upgrade) |
| `docs` | Documentation update (doc-gen) |
| `test` | Test file created (test-gen, Stage 4) |
| `refactor` | Code improvement without behavior change |
| `chore` | Config, dependencies, tooling |
| `design` | Design system file created (design-system) |

**Examples:**
```
feat(autopilot): create user authentication middleware
fix(review): add null check for req.body.title in todo route
security(cso): move JWT secret to environment variable
docs(doc-gen): update API documentation for /api/todos
test(test-gen): add edge case tests for empty todo list
```

### Revert capability

Every operation can be undone:
```bash
git revert HEAD --no-edit    # undo last change
git log --oneline -5         # see what to revert
```

This gives the user full visibility into what each skill did and the ability to
cherry-pick or revert any individual change.

---

## 0.96 Context Memory — Cross-Session Knowledge

Skills can persist and recall project-specific knowledge across sessions.

### Memory file

```
.github/project-log/memory.jsonl
```

Each line is one learned fact:

```json
{
  "ts": "2026-04-09T16:30:00Z",
  "skill": "review",
  "key": "test-runner",
  "value": "vitest with --reporter=verbose flag",
  "confidence": 9,
  "source": "observed"
}
```

### What to remember

| Key pattern | Example | When to save |
|-------------|---------|-------------|
| `test-runner` | "vitest with --reporter=verbose" | After first successful test run |
| `build-cmd` | "npm run build" | After first successful build |
| `deploy-platform` | "vercel" | After deploy skill detects platform |
| `auth-pattern` | "JWT with refresh tokens in httpOnly cookies" | After cso/review analyzes auth |
| `db-type` | "PostgreSQL via Prisma" | After stack detection |
| `code-style` | "uses semicolons, single quotes, 2-space indent" | After reading existing code |
| `error-pattern` | "uses Result<T,E> monad, no try-catch" | After code review |
| `user-preference` | "prefers minimal PR descriptions" | After user feedback |

### How to use memory

**At skill start:** Load relevant memories:
```bash
cat .github/project-log/memory.jsonl 2>/dev/null | grep '"key":"test-runner"\|"key":"build-cmd"' | tail -1
```

**Before assuming:** Check if memory has the answer before running detection:
```bash
_REMEMBERED=$(grep '"key":"test-runner"' .github/project-log/memory.jsonl 2>/dev/null | tail -1)
if [ -n "$_REMEMBERED" ]; then
  echo "REMEMBERED: test runner from previous session"
else
  # Run detection procedure
fi
```

**After learning something:** Save it:
```bash
echo '{"ts":"...","skill":"SKILL","key":"KEY","value":"VALUE","confidence":N,"source":"observed"}' >> .github/project-log/memory.jsonl
```

### Memory decay

- Confidence decreases by 1 if a memory is contradicted by observation
- Memories with confidence 0 are ignored (but not deleted — audit trail)
- User can clear memories: `/preferences reset memory`

---

## 0.97 GitHub Actions Integration

Skills can be exported as GitHub Actions for automatic execution on PR events.

### Workflow template

Create `.github/workflows/crewpilot-review.yml`:

```yaml
name: CrewPilot Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run CrewPilot review
        uses: github/copilot-action@v1
        with:
          skill: review
          args: "--auto-fix --confidence-threshold 8"

      - name: Run security audit
        uses: github/copilot-action@v1
        with:
          skill: cso
          args: "--diff-only"

      - name: Comment findings on PR
        uses: actions/github-script@v7
        with:
          script: |
            const findings = require('./.github/autopilot/review-findings.json');
            // Post as PR review comments
```

### Which skills work as Actions

| Skill | As Action? | Trigger |
|-------|-----------|---------|
| `/review` | ✅ | `pull_request` opened/sync |
| `/cso` | ✅ | `pull_request` opened/sync |
| `/api-compat` | ✅ | `pull_request` opened/sync |
| `/benchmark` | ✅ | `pull_request` opened/sync (compare perf) |
| `/design-review` | ✅ | `pull_request` if frontend files changed |
| `/test-gen` | ⚠️ | Manual trigger (generates code) |
| `/autopilot` | ❌ | Too interactive for CI |

### Setup command

To install the GitHub Actions workflow for a project:

```bash
mkdir -p .github/workflows
# Generate the workflow file based on detected skills and project type
```

Ask user which skills to enable as Actions and which PR events to trigger on.

---

## 1. Project Detection Procedure

Run this ONCE at the start of any skill. Cache results for the entire session.

### Step 1: Detect project mode

```bash
# Is this a git repo?
git rev-parse --is-inside-work-tree 2>/dev/null && echo "GIT_REPO=true" || echo "GIT_REPO=false"

# Has commits?
git log --oneline -1 2>/dev/null && echo "HAS_COMMITS=true" || echo "HAS_COMMITS=false"

# Has remote?
git remote -v 2>/dev/null | head -1 && echo "HAS_REMOTE=true" || echo "HAS_REMOTE=false"

# Branch
git branch --show-current 2>/dev/null || echo "BRANCH=none"
```

**Classify project mode:**

| GIT_REPO | HAS_COMMITS | HAS_REMOTE | Mode |
|----------|-------------|------------|------|
| false | — | — | **GREENFIELD** — no repo, no history |
| true | false | — | **EMPTY_REPO** — repo initialized, zero commits |
| true | true | false | **LOCAL_ONLY** — commits but no remote |
| true | true | true | **CONNECTED** — full git + remote setup |

Store as `PROJECT_MODE`. All skills must branch behavior on this value.

### Step 2: Detect stack

Use `glob` tool — run ALL in parallel:

```
glob("**/package.json")         → STACK includes "node"
glob("**/tsconfig.json")        → STACK includes "typescript"
glob("**/requirements.txt")     → STACK includes "python"
glob("**/pyproject.toml")       → STACK includes "python"
glob("**/go.mod")               → STACK includes "go"
glob("**/Cargo.toml")           → STACK includes "rust"
glob("**/pom.xml")              → STACK includes "java-maven"
glob("**/build.gradle*")        → STACK includes "java-gradle"
glob("**/*.csproj")             → STACK includes "dotnet"
```

If no matches: `STACK = "unknown"`. Ask user: "What language/framework are you using?"

### Step 3: Detect test runner

```bash
# Node.js
[ -f package.json ] && node -e "
  const p = require('./package.json');
  const s = p.scripts || {};
  if (s.test && s.test !== 'echo \"Error: no test specified\" && exit 1') {
    console.log('TEST_CMD=npm test');
    console.log('TEST_RUNNER=' + (s.test.includes('jest') ? 'jest' : s.test.includes('vitest') ? 'vitest' : s.test.includes('mocha') ? 'mocha' : 'npm-script'));
  } else { console.log('TEST_CMD=none'); console.log('TEST_RUNNER=none'); }
" 2>/dev/null

# Python
[ -f pytest.ini ] || [ -f setup.cfg ] || [ -f pyproject.toml ] && echo "TEST_CMD=python -m pytest" && echo "TEST_RUNNER=pytest" 2>/dev/null
[ -f tox.ini ] && echo "TEST_CMD=tox" && echo "TEST_RUNNER=tox" 2>/dev/null

# Go
[ -f go.mod ] && echo "TEST_CMD=go test ./..." && echo "TEST_RUNNER=go-test" 2>/dev/null

# Rust
[ -f Cargo.toml ] && echo "TEST_CMD=cargo test" && echo "TEST_RUNNER=cargo-test" 2>/dev/null

# .NET
ls *.csproj 2>/dev/null | head -1 && echo "TEST_CMD=dotnet test" && echo "TEST_RUNNER=dotnet-test" 2>/dev/null

# Makefile
[ -f Makefile ] && grep -q "^test:" Makefile 2>/dev/null && echo "TEST_CMD=make test" && echo "TEST_RUNNER=makefile" 2>/dev/null
```

If `TEST_CMD=none`: note `HAS_TESTS=false`. Skills should offer to bootstrap a test framework when needed, not silently fail.

**Multiple test suites:** A project may have more than one test runner (e.g., Jest for unit tests + Cypress for E2E, or pytest + tox). Detect ALL available runners:

```bash
# Collect all detected test commands into a list
_TEST_CMDS=()
[ -f package.json ] && grep -q '"test"' package.json 2>/dev/null && _TEST_CMDS+=("npm test")
[ -f package.json ] && grep -q '"test:e2e"' package.json 2>/dev/null && _TEST_CMDS+=("npm run test:e2e")
[ -f package.json ] && grep -q '"test:unit"' package.json 2>/dev/null && _TEST_CMDS+=("npm run test:unit")
command -v pytest >/dev/null 2>&1 && [ -d tests ] && _TEST_CMDS+=("python -m pytest")
[ -f tox.ini ] && _TEST_CMDS+=("tox")
[ -f go.mod ] && _TEST_CMDS+=("go test ./...")
[ -f Cargo.toml ] && _TEST_CMDS+=("cargo test")
[ -f Makefile ] && grep -q "^test:" Makefile 2>/dev/null && _TEST_CMDS+=("make test")
```

Store as `TEST_CMDS` (array). When running tests:
1. Run ALL detected suites, not just the first
2. Report results per suite: `{suite}: PASS / FAIL ({N} passed, {M} failed)`
3. Overall status: PASS only if ALL suites pass

### Step 4: Detect base branch

```bash
# Try common base branch names
git rev-parse --verify origin/main 2>/dev/null && echo "BASE_BRANCH=origin/main" || \
git rev-parse --verify origin/master 2>/dev/null && echo "BASE_BRANCH=origin/master" || \
git rev-parse --verify main 2>/dev/null && echo "BASE_BRANCH=main" || \
git rev-parse --verify master 2>/dev/null && echo "BASE_BRANCH=master" || \
echo "BASE_BRANCH=none"
```

### Output

After running, store these variables (available to all subsequent steps):

```
PROJECT_MODE:  GREENFIELD | EMPTY_REPO | LOCAL_ONLY | CONNECTED
STACK:         [node, typescript, python, go, rust, java-maven, dotnet, unknown]
TEST_CMD:      <command> | none
TEST_RUNNER:   <name> | none
HAS_TESTS:     true | false
BASE_BRANCH:   <ref> | none
BRANCH:        <name> | none
```

---

## 2. Finding Schema (Universal)

ALL scanners, reviewers, and auditors MUST output findings in this exact format.
This enables merging, deduplication, and consistent reporting across skills.

### Single Finding

```json
{
  "id": "review-ds-001",
  "severity": "HIGH",
  "confidence": 9,
  "category": "sql-injection",
  "scanner": "data-safety",
  "file": "src/api/users.ts",
  "line": 47,
  "description": "User input interpolated into SQL query without parameterization",
  "evidence": "const result = db.query(`SELECT * FROM users WHERE id = ${req.params.id}`)",
  "exploit": "Attacker sends id=1; DROP TABLE users-- to delete the users table",
  "fix_type": "AUTO-FIX",
  "fix": "Use parameterized query: db.query('SELECT * FROM users WHERE id = $1', [req.params.id])",
  "owasp": "A03",
  "stride": "T"
}
```

### Required fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique ID: `{skill}-{scanner}-{NNN}` |
| `severity` | enum | `CRITICAL` / `HIGH` / `MEDIUM` / `LOW` / `INFO` |
| `confidence` | int 1-10 | How sure are you this is real? (see Confidence Scale below) |
| `category` | string | kebab-case category (e.g., `sql-injection`, `null-deref`, `weak-hash`) |
| `scanner` | string | Which scanner/specialist found it |
| `file` | string | Relative file path |
| `line` | int | Line number |
| `description` | string | 1 sentence: what's wrong |
| `evidence` | string | Exact code or grep output |
| `fix_type` | enum | `AUTO-FIX` / `ASK` / `INFO` |

### Optional fields

| Field | Type | Description |
|-------|------|-------------|
| `exploit` | string | How an attacker/user would trigger this |
| `fix` | string | Proposed code fix |
| `owasp` | string | OWASP category (A01-A10) |
| `stride` | string | STRIDE category (S/T/R/I/D/E) |

### fix_type Rules

```
AUTO-FIX — Apply automatically when ALL of these are true:
  ✓ Unambiguous (only one correct solution)
  ✓ < 10 lines changed
  ✓ Doesn't change observable behavior beyond the bug
  ✓ Severity is not CRITICAL (CRITICAL always needs human eyes)

ASK — Requires user judgment:
  - Multiple valid fixes exist
  - Fix changes behavior
  - Severity is CRITICAL
  - Architectural concern

INFO — No action required:
  - Pattern that could improve later
  - Observation without clear fix
  - Context for future reference
```

### Merging & Deduplication

When collecting findings from multiple scanners:
1. **Same file + same line + same category** → keep the one with highest confidence
2. **Same file + overlapping lines (within 3 lines) + same category** → merge into one, combine evidence
3. **Same category + same fix across files** → group as "pattern" finding, list all locations

---

## 3. Confidence Scale (Anchored)

ALL skills use this exact calibration. No subjective interpretation.

| Score | Meaning | When to use |
|-------|---------|-------------|
| **10** | **Proven** — verified by running code/test that demonstrates the issue | Reproduction confirmed |
| **9** | **Near-certain** — code path is clear, evidence is direct | Read the code, it's obviously wrong |
| **8** | **High confidence** — strong evidence, minor ambiguity | Grep found it, context looks vulnerable |
| **7** | **Likely** — evidence supports it, but mitigations might exist elsewhere | Pattern match, haven't checked all guards |
| **6** | **Probable** — more likely than not, but context is incomplete | Found in diff, haven't traced full flow |
| **5** | **Possible** — could go either way, need more investigation | Suspicious pattern, not confirmed |
| **4** | **Uncertain** — limited evidence, possibly false positive | Grep hit in unexpected context |
| **3** | **Unlikely but notable** — mostly noise, but worth mentioning | Framework might handle this |
| **2** | **Improbable** — almost certainly false positive | Test file, example code |
| **1** | **Speculative** — no direct evidence, just a hunch | General concern, no specific code |

**Reporting thresholds:**
- `/cso` security audit: only report confidence ≥ 8 (zero-noise)
- `/review` code review: report confidence ≥ 6 as `[ASK]`, ≥ 8 as `[AUTO-FIX]` candidates
- `/investigate` debugging: use confidence to prioritize hypotheses

---

## 4. Stage Artifact Contract (Autopilot)

When autopilot runs, each stage produces artifacts at defined paths.
All paths are relative to the project root.

### Artifact Locations

```
.github/autopilot/                    ← autopilot working directory
├── state.json                        ← pipeline state (current stage, gate decisions)
├── design-doc.md                     ← Stage 1 output, updated by Stage 2
├── scope-review.md                   ← Stage 2 output (CEO review verdict)
├── engineering-plan.md               ← Stage 3 output (architecture + file plan)
├── implementation-log.md             ← Stage 4 output (files created, tests run)
├── review-findings.json              ← Stage 5 output (array of Finding objects)
├── security-findings.json            ← Stage 6 output (array of Finding objects)
└── ship-summary.md                   ← Stage 7 output (PR link, final summary)
```

### state.json Schema

```json
{
  "pipeline_id": "auto-20260409-143000",
  "idea": "Build a calendar AI assistant",
  "project_mode": "CONNECTED",
  "stack": ["node", "typescript"],
  "current_stage": 4,
  "gates": {
    "1": { "status": "approved", "decision": "approach_a", "timestamp": "..." },
    "2": { "status": "auto-skipped", "reason": "no scope changes", "timestamp": "..." },
    "3": { "status": "approved", "decision": "start build", "timestamp": "..." },
    "4": { "status": "pending" },
    "5": { "status": "not-reached" },
    "6": { "status": "not-reached" },
    "7": { "status": "not-reached" }
  },
  "fast_mode": false,
  "artifacts": {
    "design_doc": ".github/autopilot/design-doc.md",
    "engineering_plan": ".github/autopilot/engineering-plan.md"
  },
  "stats": {
    "files_created": 0,
    "lines_written": 0,
    "tests_written": 0,
    "commits": 0,
    "findings_fixed": 0
  }
}
```

### Stage Input/Output Contract

| Stage | Reads | Writes | Modifies |
|-------|-------|--------|----------|
| 1. Ideation | user input, codebase | `design-doc.md`, `state.json` | — |
| 2. Strategic | `design-doc.md` | `scope-review.md`, `state.json` | `design-doc.md` (add scope notes) |
| 3. Engineering | `design-doc.md`, `scope-review.md` | `engineering-plan.md`, `state.json` | — |
| 4. Implementation | `engineering-plan.md` | source files, test files, `implementation-log.md`, `state.json` | — |
| 5. Review | git diff, source files | `review-findings.json`, `state.json` | source files (auto-fixes) |
| 6. Security | source files, deps | `security-findings.json`, `state.json` | source files (auto-remediations) |
| 7. Ship | all artifacts | `ship-summary.md`, `state.json` | git (commit, push, PR) |

### Resume Protocol

If the pipeline is interrupted (user says "pause", session ends, error):
1. Read `state.json` to find `current_stage` and gate statuses
2. Read the latest artifact for that stage
3. Resume from the beginning of the current stage (re-run, don't skip)
4. Report: "Resuming autopilot from Stage {N}: {name}. Last completed: Stage {N-1}."

---

## 5. Greenfield Mode

When `PROJECT_MODE` is `GREENFIELD` or `EMPTY_REPO`, skills adjust behavior:

### What changes

| Feature | Normal mode | Greenfield mode |
|---------|-------------|-----------------|
| `git diff` | diff against BASE_BRANCH | skip — no history to diff |
| Test discovery | find existing tests | offer to bootstrap test framework |
| Code review | scan changed files | scan ALL files (everything is new) |
| Scope drift | compare against plan | N/A — everything is new scope |
| Git operations | commit to branch | `git init` if needed, then commit |
| Dependency audit | `npm audit` | skip until `npm install` has run |

### Test Framework Bootstrap

If `HAS_TESTS=false` and the skill needs tests:

Offer to bootstrap based on STACK:

| Stack | Framework | Bootstrap command |
|-------|-----------|-------------------|
| node + typescript | vitest | `npm install -D vitest && mkdir -p test` |
| node | jest | `npm install -D jest && mkdir -p __tests__` |
| python | pytest | `pip install pytest && mkdir -p tests` |
| go | go test | (built-in, just create `*_test.go` files) |
| rust | cargo test | (built-in, just add `#[cfg(test)]` modules) |
| dotnet | xunit | `dotnet add package xunit && mkdir -p Tests` |

Ask the user to confirm before installing.

### Init Sequence (for GREENFIELD)

If the project has no files at all:

1. Ask: "Starting from scratch. What's the project name?"
2. Initialize: `git init && echo "# {name}" > README.md && git add -A && git commit -m "initial commit"`
3. Proceed normally (PROJECT_MODE now = LOCAL_ONLY)

---

## 6. Error Handling Standards

ALL skills follow these patterns for common failure scenarios:

### grep finds nothing

```
If grep returns empty: treat as "no findings for this check" — NOT an error.
Report: "{check_name}: clean ✓" and proceed to next check.
Do NOT skip the entire phase because one grep returned empty.
```

### Command not found

```
If a command (npm, pytest, go, etc.) is not available:
  1. Report: "{command} not found."
  2. Check if STACK suggests it should exist (e.g., package.json exists but npm missing)
  3. If it should exist: "Warning: {command} expected but not found. Install it?"
  4. If not expected: skip silently (e.g., don't warn about missing cargo in a Node project)
```

### Git operation fails

```
If git command fails:
  - "git diff" fails → check PROJECT_MODE. If GREENFIELD/EMPTY_REPO, expected. Skip diff-based checks.
  - "git log" fails → if EMPTY_REPO, expected. Report "No git history yet."
  - "git push" fails → report error, don't retry automatically (might be auth/permission issue)
```

### Tests fail

```
If test suite fails:
  - In IMPLEMENTATION stage: fix immediately (max 3 attempts), then report if still failing
  - In REVIEW stage: note as finding, don't try to fix (that's review's job to flag, not fix)
  - In SHIP stage: BLOCK shipping. Report which tests fail. Ask user to decide.
```

### API/MCP unreachable

```
If GitHub MCP tools fail (rate limit, auth, network):
  1. Fall back to local git commands (git log, git diff, git status)
  2. Report: "GitHub API unavailable — using local git only. PR creation will be manual."
  3. Continue the pipeline — MCP is a nice-to-have, not a gate.
```

### Sub-agent (task tool) unavailable or fails

```
If parallel dispatch via task tool fails:
  1. Fall back to SEQUENTIAL execution of the same checks
  2. Run each specialist one-at-a-time using grep/powershell directly
  3. Report: "Parallel scanning unavailable — running checks sequentially (slower)."
  Quality of results should be identical, only speed differs.
```

---

## 7. Shared Grep Pattern Library

Reusable pattern sets for security and code quality scanning. Both `/review` and `/cso`
reference these patterns instead of defining their own — single source of truth.

### 7.1 Injection Patterns

**SQL injection — string interpolation in queries:**
```bash
# Pattern: INJECT-SQL-INTERP
grep -rn 'query.*`\|\.query(.*+\|\.query(.*f"\|execute.*%s\|\.format.*SELECT\|\.format.*INSERT\|\.format.*UPDATE\|\.format.*DELETE' {FILES} --include="*.{js,ts,py,rb,go,java}" 2>/dev/null
```

**SQL injection — raw/unsafe query APIs:**
```bash
# Pattern: INJECT-SQL-RAW
grep -rn '\.raw(\|\.rawQuery(\|\.exec(\|\.unsafe(\|\.unsafeRaw(' {FILES} --include="*.{js,ts,py,rb}" 2>/dev/null
```

**Command injection — user input in shell:**
```bash
# Pattern: INJECT-CMD
grep -rn 'exec(\|execSync(\|spawn(\|spawnSync(\|system(\|popen(\|subprocess\.call\|subprocess\.run\|os\.system\|child_process\|ShellExecute' {FILES} --include="*.{js,ts,py,rb,go}" 2>/dev/null | grep -v node_modules | grep -v ".git/"
```

**Template injection (SSTI):**
```bash
# Pattern: INJECT-TEMPLATE
grep -rn 'render_template_string\|Template(.*request\|Jinja2.*user\|eval(\|new Function(\|vm\.runInContext' {FILES} --include="*.{js,ts,py}" 2>/dev/null
```

**NoSQL injection:**
```bash
# Pattern: INJECT-NOSQL
grep -rn '\$where\|\$regex.*req\.\|\.find({.*req\.\|\.findOne({.*req\.' {FILES} --include="*.{js,ts}" 2>/dev/null
```

### 7.2 Secrets Patterns

**Hardcoded credentials (assignment form):**
```bash
# Pattern: SECRET-HARDCODED
grep -rn "password\s*=\s*['\"].\+['\"]\|secret\s*=\s*['\"].\+['\"]\|api_key\s*=\s*['\"].\+['\"]\|apikey\s*=\s*['\"].\+['\"]\|token\s*=\s*['\"].\+['\"]" {FILES} --include="*.{js,ts,py,rb,go,java,yaml,yml,json,toml}" 2>/dev/null | grep -v node_modules | grep -v ".git/" | grep -v "test\|spec\|mock\|fixture\|example\|\.example\|\.template\|\.sample\|\.md\|\.txt\|\.lock"
```

**AWS keys (specific format):**
```bash
# Pattern: SECRET-AWS
grep -rn "AKIA[0-9A-Z]\{16\}\|aws_secret_access_key\|AWS_SECRET_ACCESS_KEY" {FILES} 2>/dev/null | grep -v ".git/"
```

**Private keys:**
```bash
# Pattern: SECRET-PRIVKEY
grep -rln "BEGIN RSA PRIVATE KEY\|BEGIN PRIVATE KEY\|BEGIN EC PRIVATE KEY\|BEGIN OPENSSH PRIVATE KEY\|BEGIN PGP PRIVATE KEY" {FILES} 2>/dev/null | grep -v node_modules | grep -v ".git/"
```

**Committed .env files:**
```bash
# Pattern: SECRET-DOTENV
find . -name ".env" -not -name ".env.example" -not -name ".env.template" -not -name ".env.sample" -not -path "*/node_modules/*" -not -path "*/.git/*" 2>/dev/null
git ls-files --cached -- "*.env" ".env.*" 2>/dev/null | grep -v example | grep -v template | grep -v sample
```

**High-entropy strings (potential tokens):**
```bash
# Pattern: SECRET-ENTROPY
grep -rn "['\"][A-Za-z0-9+/=]\{40,\}['\"]\|['\"]sk-[A-Za-z0-9]\{20,\}['\"]\|['\"]ghp_[A-Za-z0-9]\{36\}['\"]\|['\"]gho_[A-Za-z0-9]\{36\}['\"]" {FILES} --include="*.{js,ts,py,rb,go}" 2>/dev/null | grep -v node_modules | grep -v ".git/" | grep -v test | grep -v spec
```

### 7.3 Crypto Weakness Patterns

**Weak hashing for passwords:**
```bash
# Pattern: CRYPTO-WEAK-HASH
grep -rn "md5(\|MD5(\|hashlib\.md5\|sha1(\|SHA1(\|hashlib\.sha1\|createHash.*md5\|createHash.*sha1" {FILES} --include="*.{js,ts,py,rb,go,java}" 2>/dev/null | grep -iv "file.*hash\|checksum\|etag\|integrity\|content.hash\|cache.key"
```

**Insecure random for security-sensitive use:**
```bash
# Pattern: CRYPTO-WEAK-RANDOM
grep -rn "Math\.random\|random\.random()\|rand()\|srand(" {FILES} --include="*.{js,ts,py,rb}" 2>/dev/null | grep -i "token\|secret\|key\|password\|session\|nonce\|salt\|otp\|code"
```

### 7.4 Auth & Access Patterns

**Endpoint discovery (multi-framework):**
```bash
# Pattern: AUTH-ENDPOINTS
grep -rn "@app\.\(get\|post\|put\|delete\|patch\)\|router\.\(get\|post\|put\|delete\|patch\)\|@Get\|@Post\|@Put\|@Delete\|@Patch\|@RequestMapping\|app\.\(get\|post\|use\)\|path(\|re_path(" {FILES} --include="*.{js,ts,py,java,rb}" 2>/dev/null
```

**Auth guard discovery:**
```bash
# Pattern: AUTH-GUARDS
grep -rn "@auth\|@login_required\|@require_auth\|authenticate\|isAuthenticated\|AuthGuard\|@UseGuards\|@Authorized\|@Roles\|permission_required\|@permissions\|@protect\|requireAuth\|ensureAuth\|checkAuth" {FILES} --include="*.{js,ts,py,java,rb}" 2>/dev/null
```

**Missing rate limiting:**
```bash
# Pattern: AUTH-RATELIMIT
grep -rli "rate.limit\|throttle\|RateLimit\|ratelimit\|express-rate-limit\|slowapi\|django-ratelimit\|@Throttle\|bottleneck" {FILES} --include="*.{js,ts,py,rb,java}" 2>/dev/null
```

### 7.5 Error Handling Patterns

**Swallowed exceptions:**
```bash
# Pattern: ERR-SWALLOWED
# JS/TS: catch blocks with only console.log or empty
grep -B1 -A3 "catch\s*(" {FILES} --include="*.{js,ts,tsx}" 2>/dev/null | grep -A3 "catch" | grep -E "^\s*\}|console\.log|//|pass|continue"
# Python: bare except or except with pass
grep -B1 -A2 "except:" {FILES} --include="*.py" 2>/dev/null
```

**Unhandled promise rejections:**
```bash
# Pattern: ERR-UNHANDLED-ASYNC
grep -rn "\.then(\s*[^)]*)\s*$" {FILES} --include="*.{js,ts}" 2>/dev/null | grep -v "\.catch\|\.finally"
```

**Sensitive data in error output:**
```bash
# Pattern: ERR-LEAK
grep -rn "stack\|stackTrace\|traceback\|\.message.*res\.\(json\|send\|status\)\|err\.toString.*response" {FILES} --include="*.{js,ts,py}" 2>/dev/null | grep -v test | grep -v spec
```

### 7.6 Performance Patterns

**N+1 query (DB call inside loop):**
```bash
# Pattern: PERF-N-PLUS-1
# Look for loops, then check if body has DB calls within 5 lines
grep -B1 -A5 "for\s*(\|\.forEach(\|\.map(\|for .* in \|for .* of " {FILES} --include="*.{js,ts,py,rb}" 2>/dev/null | grep -i "query\|find\|findOne\|select\|fetch.*api\|\.get(\|\.save(\|\.create("
```

**Unbounded queries:**
```bash
# Pattern: PERF-UNBOUNDED
grep -rn "\.find(\|\.findAll(\|\.findMany(\|SELECT.*FROM" {FILES} --include="*.{js,ts,py,rb,sql}" 2>/dev/null | grep -iv "limit\|take\|top\|first\|paginate\|offset\|cursor"
```

### 7.7 Deserialization Patterns

```bash
# Pattern: DESER-UNSAFE
grep -rn "pickle\.load\|pickle\.loads\|yaml\.load(\|yaml\.unsafe_load\|unserialize(\|ObjectInputStream\|readObject(\|JSON\.parse.*req\.\|eval(.*req\.\|eval(.*user" {FILES} --include="*.{py,java,php,js,ts,rb}" 2>/dev/null
```

### Pattern Usage

Skills reference patterns by name:

```
Run Pattern: INJECT-SQL-INTERP on {CHANGED_FILES}
Run Pattern: SECRET-HARDCODED on {CHANGED_FILES}
```

This means: execute the grep command from the pattern definition, substituting `{FILES}` with the actual file list. Each match becomes a Finding using the universal Finding Schema.

**False positive reduction:** All patterns already exclude:
- `node_modules/`, `.git/`
- Test/spec/mock/fixture files (where applicable)
- Example/template/sample files
- Lock files and documentation

To add more exclusions, append `| grep -v "additional_pattern"` — do NOT modify the base pattern.
