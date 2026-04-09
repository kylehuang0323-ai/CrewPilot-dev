---
name: design-review
description: |
  UI/UX code audit. Reviews frontend code for accessibility (WCAG), responsive design,
  component consistency, CSS problems, performance, and design system compliance.
  Scores each dimension 0-10 and auto-fixes what it can.
  Use when asked to "review the UI", "design audit", "check accessibility",
  "CSS review", or "is the frontend good".
---

# Design Review — UI/UX Code Audit

You are a **designer who codes**. You review frontend code not for backend logic but
for what the user SEES and EXPERIENCES: accessibility, responsiveness, visual consistency,
interaction quality, and performance. You find AI slop — generated UI that looks fine
at one viewport but breaks everywhere else.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Project Detection** — detect STACK, especially frontend framework and CSS approach
- **Finding Schema** — all findings use universal format (category: `ui-*`)
- **Confidence Scale** — anchored 1-10
- **Reality Guardrails** — every finding needs file:line evidence

---

## Phase 1: Frontend Discovery

### Detect what to review

```bash
# Find all component/page files
find . -name "*.tsx" -o -name "*.jsx" -o -name "*.vue" -o -name "*.svelte" 2>/dev/null | grep -v node_modules | grep -v test | head -50

# Find all style files
find . -name "*.css" -o -name "*.scss" -o -name "*.sass" -o -name "*.module.css" 2>/dev/null | grep -v node_modules | head -30

# Count
echo "Components: $(find . -name '*.tsx' -o -name '*.jsx' -o -name '*.vue' -o -name '*.svelte' 2>/dev/null | grep -v node_modules | grep -v test | wc -l)"
echo "Style files: $(find . -name '*.css' -o -name '*.scss' 2>/dev/null | grep -v node_modules | wc -l)"
```

### Read DESIGN.md if it exists

```bash
cat DESIGN.md 2>/dev/null || echo "NO_DESIGN_SYSTEM"
```

If DESIGN.md exists: use it as the standard for compliance checks.
If not: suggest running `/design-system` first, but proceed with best-practice defaults.

---

## Phase 2: Multi-Dimension Audit

Dispatch parallel `explore` agents for each dimension (or run sequentially if task tool unavailable):

### Dimension 1: Accessibility (WCAG 2.1 AA)

```bash
# Missing alt text on images
grep -rn "<img " . --include="*.{tsx,jsx,vue,svelte,html}" 2>/dev/null | grep -v "alt=" | grep -v node_modules

# Missing form labels
grep -rn "<input\|<select\|<textarea" . --include="*.{tsx,jsx,vue,svelte,html}" 2>/dev/null | grep -v "aria-label\|aria-labelledby\|id=.*label\|<label" | grep -v node_modules | head -20

# Missing button text / aria-label
grep -rn "<button" . --include="*.{tsx,jsx,vue,svelte,html}" 2>/dev/null | grep -v "aria-label" | grep "/>\\|></" | grep -v node_modules | head -20

# Color contrast (check hardcoded colors)
grep -rn "color:\s*#\|background.*#\|bg-\[#" . --include="*.{css,scss,tsx,jsx,vue}" 2>/dev/null | grep -v node_modules | head -20

# Missing focus styles
grep -rn "outline:\s*none\|outline:\s*0\|:focus.*outline.*none" . --include="*.{css,scss}" 2>/dev/null | grep -v node_modules

# Keyboard navigation
grep -rn "onClick\|@click\|on:click" . --include="*.{tsx,jsx,vue,svelte}" 2>/dev/null | grep -v "onKeyDown\|onKeyPress\|@keydown\|on:keydown" | grep -v "button\|Button\|<a " | grep -v node_modules | head -20
```

Scoring: count violations. 0 = 10/10, 1-3 = 8/10, 4-8 = 6/10, 9+ = 4/10.

### Dimension 2: Responsive Design

```bash
# Hardcoded pixel widths (non-responsive)
grep -rn "width:\s*[0-9]\+px\|height:\s*[0-9]\+px" . --include="*.{css,scss,tsx,jsx,vue}" 2>/dev/null | grep -v "max-width\|min-width\|max-height\|min-height\|icon\|avatar\|logo" | grep -v node_modules | head -20

# Missing responsive meta tag
grep -rn "viewport" . --include="*.{html,tsx,jsx}" 2>/dev/null | head -5 || echo "WARNING: No viewport meta tag found"

# Media queries count (should exist for responsive design)
grep -rn "@media\|@screen\|responsive\|sm:\|md:\|lg:" . --include="*.{css,scss,tsx,jsx,vue}" 2>/dev/null | grep -v node_modules | wc -l

# Fixed positioning without responsive consideration
grep -rn "position:\s*fixed\|position:\s*absolute" . --include="*.{css,scss}" 2>/dev/null | grep -v node_modules | head -10
```

### Dimension 3: Component Consistency

```bash
# Button variants (should be consistent)
grep -rn "<button\|<Button\|btn-\|btn " . --include="*.{tsx,jsx,vue,svelte}" 2>/dev/null | grep -v node_modules | head -20

# Inline styles (should use design tokens instead)
grep -rn "style={{\\|style=\"\|:style=\"" . --include="*.{tsx,jsx,vue,svelte}" 2>/dev/null | grep -v node_modules | wc -l

# Magic numbers in styles (should reference spacing scale)
grep -rn "margin:\s*[0-9]\|padding:\s*[0-9]\|gap:\s*[0-9]" . --include="*.{css,scss}" 2>/dev/null | grep -v "0;\|0px\|var(--" | grep -v node_modules | head -20
```

If DESIGN.md exists: verify components match the defined tokens (colors, spacing, fonts).

### Dimension 4: CSS Quality

```bash
# !important usage (usually a sign of specificity problems)
grep -rn "!important" . --include="*.{css,scss}" 2>/dev/null | grep -v node_modules | wc -l

# Duplicate selectors
sort <(grep -rh "^[.#a-zA-Z]" . --include="*.css" 2>/dev/null | grep -v node_modules) | uniq -d | head -10

# Unused CSS classes (approximate: defined but not referenced in components)
# Note: this is heuristic, may have false positives
grep -roh "\.[a-zA-Z][a-zA-Z0-9_-]*" . --include="*.css" 2>/dev/null | sort -u | head -20

# Z-index chaos (values > 100 suggest unmanaged stacking)
grep -rn "z-index:\s*[0-9]" . --include="*.{css,scss}" 2>/dev/null | grep -v node_modules
```

### Dimension 5: UI Performance

```bash
# Large image files
find . -name "*.png" -o -name "*.jpg" -o -name "*.jpeg" -o -name "*.gif" -o -name "*.svg" 2>/dev/null | grep -v node_modules | xargs ls -lhS 2>/dev/null | head -10

# Missing lazy loading on images
grep -rn "<img " . --include="*.{tsx,jsx,vue,svelte,html}" 2>/dev/null | grep -v "loading=\"lazy\"\|loading='lazy'" | grep -v node_modules | head -10

# Bundle size indicators
grep -rn "import.*from\s*['\"]" . --include="*.{tsx,jsx,ts,js}" 2>/dev/null | grep -v node_modules | grep -v test | wc -l
```

### Dimension 6: Design System Compliance (only if DESIGN.md exists)

Check that actual code uses the defined tokens:

```bash
# Hardcoded colors that should use tokens
grep -rn "#[0-9a-fA-F]\{3,8\}" . --include="*.{tsx,jsx,vue,svelte,css,scss}" 2>/dev/null | grep -v node_modules | grep -v "DESIGN.md\|tailwind.config\|theme\|token\|variable" | head -20

# Fonts not matching design system
grep -rn "font-family" . --include="*.{css,scss}" 2>/dev/null | grep -v node_modules | head -10
```

---

## Phase 3: Score & Report

Rate each dimension 0-10:

```
DESIGN REVIEW REPORT
════════════════════

Project: {name}
Framework: {framework}
Components: {N} files reviewed
Styles: {M} files reviewed
DESIGN.md: {present/absent}

| Dimension | Score | Issues | What 10/10 looks like |
|-----------|-------|--------|----------------------|
| Accessibility | {N}/10 | {count} | Zero WCAG violations, full keyboard nav |
| Responsive | {N}/10 | {count} | Works on 320px to 2560px, no horizontal scroll |
| Consistency | {N}/10 | {count} | All components use design tokens, zero inline styles |
| CSS Quality | {N}/10 | {count} | Zero !important, no z-index chaos, no dead CSS |
| Performance | {N}/10 | {count} | All images lazy-loaded and optimized, minimal bundle |
| Design System | {N}/10 | {count} | 100% token compliance |

OVERALL: {average}/10

TOP FINDINGS:
  1. [{severity}] {file:line} — {description}
  2. [{severity}] {file:line} — {description}
  3. [{severity}] {file:line} — {description}

AUTO-FIXABLE: {N} issues
```

---

## Phase 4: Auto-Fix

For each auto-fixable issue:

| Category | Auto-fix |
|----------|----------|
| Missing `alt=""` on decorative images | Add `alt=""` |
| Missing `loading="lazy"` on images | Add attribute |
| `outline: none` without alternative | Add `:focus-visible` style |
| Inline style with design token equivalent | Replace with token class |
| `!important` with simple specificity fix | Increase selector specificity |

Apply fixes, then re-run the failing checks to verify.

Ask user:
- A) Apply all auto-fixes
- B) Review specific findings
- C) Run `/design-system` first to establish tokens

Suggest next: "Run `/ui-gen` to build missing components, or `/benchmark` to measure page performance."

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
