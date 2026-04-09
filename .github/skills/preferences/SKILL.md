---
name: preferences
description: |
  User preference learning system. Records which findings the user approves, rejects,
  or adjusts across sessions. Builds a preference profile that filters future reviews —
  reducing noise and surfacing what the user actually cares about. Use when asked to
  "learn my preferences", "stop flagging X", "remember this", or auto-invoked by
  review/cso skills to filter results.
---

# Preference Learning — Adaptive Review Filtering

Inspired by CodeRabbit's preference learning. Your reviews get smarter over time by
remembering what the user accepts and rejects.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Finding Schema** — reads and annotates findings
- **Chronicle Protocol** — logs preference changes

---

## Architecture

```
.github/project-log/preferences.jsonl    ← preference records (append-only)
```

Each line records one user preference:

```json
{
  "ts": "2026-04-09T16:30:00Z",
  "action": "reject",
  "category": "loose-equality",
  "pattern": "== vs ===",
  "reason": "We use == null intentionally for null/undefined coalescing",
  "scope": "project",
  "confidence_adjust": -3
}
```

### Fields

| Field | Values | Meaning |
|-------|--------|---------|
| `action` | `accept` / `reject` / `adjust` / `always-fix` | User's disposition |
| `category` | Finding category from schema | Which type of finding |
| `pattern` | Regex or description | Specific pattern within category |
| `reason` | Free text | Why (for future context) |
| `scope` | `project` / `global` | Apply to this project or all projects |
| `confidence_adjust` | -5 to +5 | How much to shift confidence on future matches |

---

## Phase 1: Record Preferences (Auto-Invoked)

When `/review` or `/cso` presents findings to the user and the user responds:

| User says | Action recorded |
|-----------|----------------|
| "approve" / "fix it" | `accept` — this finding type is valuable |
| "reject" / "not a problem" / "ignore" | `reject` — filter this in future |
| "always fix these" | `always-fix` — auto-fix without asking next time |
| "adjust" / "lower severity" | `adjust` — change confidence/severity |

Log the preference:

```bash
echo '{"ts":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'","action":"ACTION","category":"CATEGORY","pattern":"PATTERN","reason":"REASON","scope":"SCOPE","confidence_adjust":N}' >> .github/project-log/preferences.jsonl
```

---

## Phase 2: Apply Preferences (Pre-Filter)

Before presenting findings in `/review` or `/cso`, load preferences:

```bash
cat .github/project-log/preferences.jsonl 2>/dev/null
```

For each finding:

1. **Match against preferences** by category + pattern
2. **If `reject` found:** Suppress the finding (don't show to user)
   Log: `"(filtered by preference: {reason})"`
3. **If `always-fix` found:** Auto-fix without asking
4. **If `adjust` found:** Apply `confidence_adjust` to the finding's confidence score
5. **If `accept` found:** Boost confidence by +1 (confirmed valuable)

### Transparency

Always report at the end of review:

```
PREFERENCE FILTER APPLIED:
  {N} findings suppressed (user previously rejected this category)
  {M} findings auto-fixed (user marked "always fix")
  {K} findings confidence-adjusted

  To see suppressed findings: type "show all"
  To reset preferences: type "reset preferences"
```

---

## Phase 3: Manage Preferences (User Commands)

| Command | Action |
|---------|--------|
| `/preferences show` | Display all recorded preferences |
| `/preferences reset` | Clear all preferences (start fresh) |
| `/preferences reset {category}` | Clear preferences for one category |
| `/preferences export` | Output preferences as shareable JSON |
| `/preferences import {file}` | Import team preferences |

### Team Sharing

Preferences can be shared across a team by committing `preferences.jsonl` to the repo:

```bash
git add .github/project-log/preferences.jsonl
git commit -m "chore: share team review preferences"
```

New team members get the team's learned preferences automatically.

---

## Phase 4: Preference Analytics

```
PREFERENCE PROFILE
══════════════════

Total preferences: {N}
  Accepted categories: {list}
  Rejected categories: {list}
  Always-fix categories: {list}

Top suppressed: {category} — suppressed {N} times across sessions
Most accepted: {category} — confirmed valuable {N} times

Noise reduction: ~{N}% fewer findings shown compared to no-preference baseline
```

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
