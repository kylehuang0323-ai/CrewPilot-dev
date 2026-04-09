---
name: dashboard
description: |
  Project progress dashboard. Generates a self-contained HTML dashboard page that
  shows: pipeline status, stage history, gate decisions, findings summary, file changes,
  timeline, and team activity. Auto-refreshes from project log files.
  Use when asked to "show progress", "project status", "dashboard", "kanban",
  or "where are we".
---

# Project Dashboard

You generate a **self-contained HTML dashboard** that the user can open in a browser
to see the full project status at a glance. No server needed, no dependencies,
just one HTML file that reads from the project's log directory.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Project Detection** — detect PROJECT_MODE at startup

---

## Phase 1: Collect Project State

Read ALL available project data in parallel:

### Pipeline state

```bash
cat .github/autopilot/state.json 2>/dev/null || echo "NO_PIPELINE"
```

### Project log (the knowledge base)

```bash
cat .github/project-log/chronicle.jsonl 2>/dev/null | tail -50 || echo "NO_LOG"
```

### Git activity

```bash
# Recent commits
git log --oneline --format='{"sha":"%h","msg":"%s","author":"%an","date":"%aI"}' -30 2>/dev/null

# Branch status
git branch -a --format='{"name":"%(refname:short)","upstream":"%(upstream:short)"}' 2>/dev/null

# File change stats (last 7 days)
git diff --stat HEAD~20 2>/dev/null | tail -1
```

### Stage artifacts

```bash
ls -la .github/autopilot/*.md .github/autopilot/*.json 2>/dev/null
```

### Findings summary

```bash
# Review findings
[ -f .github/autopilot/review-findings.json ] && echo "REVIEW_FINDINGS=$(wc -l < .github/autopilot/review-findings.json)"

# Security findings
[ -f .github/autopilot/security-findings.json ] && echo "SECURITY_FINDINGS=$(wc -l < .github/autopilot/security-findings.json)"
```

### Test status

```bash
{TEST_CMD} 2>&1 | tail -5
```

---

## Phase 2: Generate Dashboard HTML

Create a single self-contained HTML file at `.github/dashboard.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{Project Name} — Dashboard</title>
  <style>
    /* Embed all CSS inline — zero external dependencies */
  </style>
</head>
<body>
  <!-- Dashboard content generated from collected data -->
</body>
</html>
```

### Dashboard Layout

The page has 6 panels:

#### Panel 1: Pipeline Status (top banner)

```
┌─────────────────────────────────────────────────────────────────┐
│  🟢 Ideation  →  🟢 Strategy  →  🟢 Arch  →  🔵 Build  →  ⚪ Review  →  ⚪ Security  →  ⚪ Ship  │
│  ✅ approved    ✅ no changes   ✅ approved   → 8/12 files       pending       pending       pending │
└─────────────────────────────────────────────────────────────────┘
```

- 🟢 = completed, 🔵 = in progress, 🟡 = needs attention, 🔴 = blocked, ⚪ = not started
- Show gate decision under each stage
- If no pipeline (standalone skill runs): show "No active pipeline. Skills run independently."

#### Panel 2: Stats Cards (row of 4)

```
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ Files    │ │ Lines    │ │ Tests    │ │ Findings │
│ 12       │ │ 2,847    │ │ 24/24 ✅ │ │ 3 open   │
│ created  │ │ written  │ │ passing  │ │ 7 fixed  │
└──────────┘ └──────────┘ └──────────┘ └──────────┘
```

#### Panel 3: Timeline (left column, 60% width)

Chronological feed of ALL project events from `chronicle.jsonl`:

```
14:32  🚦 Gate 1 approved — Approach A selected
14:28  📋 Design doc written — "Calendar AI Assistant"
14:25  💡 Innovation insight — "Zero-input through calendar API"
14:20  🎯 Office hours — Startup mode, 3 questions asked
14:15  🚀 Autopilot started — "Build a calendar AI assistant"
```

Each entry is clickable to expand details (the full log entry).

Event types and icons:
- 🚀 pipeline start/resume
- 🎯 skill invocation
- 💡 innovation insight
- 📋 artifact created (design doc, plan, etc.)
- 🚦 gate decision
- 🔨 file created/modified
- ✅ tests passed
- ❌ tests failed / error
- 🔍 finding discovered
- 🔧 auto-fix applied
- 💬 user decision / input
- ⚠️ warning / concern

#### Panel 4: Findings Board (right column, 40% width)

Kanban-style board for findings:

```
┌─ OPEN ──────┐ ┌─ IN PROGRESS ┐ ┌─ FIXED ───────┐
│ [CRITICAL]  │ │              │ │ [AUTO-FIX]    │
│ SQL inject  │ │              │ │ Null check    │
│ api/users:47│ │              │ │ Fixed ✓       │
│             │ │              │ │               │
│ [HIGH]      │ │              │ │ [AUTO-FIX]    │
│ Missing auth│ │              │ │ Alt text      │
│ routes:12   │ │              │ │ Fixed ✓       │
└─────────────┘ └──────────────┘ └───────────────┘
```

#### Panel 5: File Tree (collapsible)

Show files created/modified during this pipeline, grouped by stage:

```
📁 Stage 4: Implementation
  ✅ src/models/user.ts (new, 45 lines)
  ✅ src/api/routes.ts (new, 120 lines)
  ✅ test/user.test.ts (new, 30 lines)

📁 Stage 5: Review fixes
  🔧 src/api/routes.ts (modified, +3 lines — null check)
```

#### Panel 6: Decision Log

All gate decisions and user inputs:

```
┌─ DECISIONS ──────────────────────────────────────────┐
│ Gate 1: Approved Approach A (Calendar webhook)       │
│ Gate 3: Approved architecture (REST + SQLite)        │
│ Review: Accepted all 3 auto-fixes                    │
│ Security: No critical findings                       │
└──────────────────────────────────────────────────────┘
```

### Styling Requirements

- Dark mode by default (easier on developer eyes), light mode toggle
- Responsive: works on mobile (stacked) and desktop (grid)
- System font stack: `-apple-system, BlinkMacSystemFont, 'Segoe UI', ...`
- Color coding: green=success, blue=progress, yellow=warning, red=critical
- Total file size < 50KB (no external resources)
- Print-friendly via `@media print`

---

## Phase 3: Open Dashboard

```bash
# Open in default browser
# Windows
start .github/dashboard.html 2>/dev/null || \
# macOS
open .github/dashboard.html 2>/dev/null || \
# Linux
xdg-open .github/dashboard.html 2>/dev/null || \
echo "Dashboard created at .github/dashboard.html — open it in your browser"
```

---

## Phase 4: Quick Status (CLI output)

If the user just wants a quick status without opening a browser, output a compact
CLI version:

```
PROJECT STATUS
══════════════

Pipeline: Stage 4/7 — Implementation (8/12 files done)
Branch: feature/calendar-ai
Last activity: 3 minutes ago

┌──────────┬──────────┬──────────┬──────────┐
│ Files: 8 │ Lines: 2K│ Tests: ✅│ Findings │
│ /12      │          │ 18/18   │ 3 open   │
└──────────┴──────────┴──────────┴──────────┘

Recent:
  14:32  🔨 Created src/api/routes.ts
  14:30  ✅ Tests: 18/18 passing
  14:28  🔨 Created src/models/user.ts

Open full dashboard? → .github/dashboard.html
```

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
