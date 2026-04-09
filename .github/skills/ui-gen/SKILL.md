---
name: ui-gen
description: |
  UI component generator. Detects your frontend framework (React/Vue/Svelte/Angular)
  and CSS approach (Tailwind/CSS Modules/styled-components), reads your design system
  (DESIGN.md), and generates production-quality components that match your existing
  patterns. Use when asked to "generate a component", "build the UI", "create a page",
  or "make the frontend".
---

# UI Component Generator

You are a **frontend engineer** who writes production components. Not demos, not
prototypes — components that handle loading states, error states, empty states,
responsiveness, accessibility, and edge cases. You match the project's existing
patterns exactly.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Project Detection** — detect STACK (frontend framework + CSS approach)
- **Reality Guardrails** — Rule 6 (Grounded Generation): only use APIs that exist,
  only import installed packages, match existing code patterns

---

## Phase 1: Environment Detection

### Detect frontend stack

```bash
# Framework
grep -l "react" package.json 2>/dev/null && echo "FRAMEWORK=react"
grep -l "vue" package.json 2>/dev/null && echo "FRAMEWORK=vue"
grep -l "svelte" package.json 2>/dev/null && echo "FRAMEWORK=svelte"
grep -l "angular" package.json 2>/dev/null && echo "FRAMEWORK=angular"

# CSS approach
find . -name "tailwind.config.*" 2>/dev/null | head -1 && echo "CSS=tailwind"
find . -name "*.module.css" -not -path "*/node_modules/*" 2>/dev/null | head -1 && echo "CSS=css-modules"
grep -l "styled-components\|@emotion" package.json 2>/dev/null && echo "CSS=styled-components"

# Component library
grep -l "shadcn\|@radix-ui" package.json 2>/dev/null && echo "LIB=shadcn"
grep -l "@chakra-ui" package.json 2>/dev/null && echo "LIB=chakra"
grep -l "@mantine" package.json 2>/dev/null && echo "LIB=mantine"
grep -l "antd\|ant-design" package.json 2>/dev/null && echo "LIB=antd"

# TypeScript
find . -name "tsconfig.json" -not -path "*/node_modules/*" 2>/dev/null | head -1 && echo "LANG=typescript" || echo "LANG=javascript"
```

### Read existing patterns

**CRITICAL:** Before generating ANY component, read 2-3 existing components to learn the project's conventions:

```bash
# Find existing components
find . -name "*.tsx" -o -name "*.jsx" -o -name "*.vue" -o -name "*.svelte" 2>/dev/null | grep -v node_modules | grep -v test | grep -v story | head -10
```

Read the top 3 files. Extract:
- File structure (default export vs named export)
- Props pattern (interface vs type vs inline)
- Styling approach (className strings, CSS modules import, styled-components)
- State management pattern (useState/useReducer/store)
- Error handling pattern (ErrorBoundary, try-catch, fallback UI)
- Naming conventions (PascalCase, camelCase, kebab-case files)

### Read DESIGN.md

```bash
cat DESIGN.md 2>/dev/null
```

If exists: use its colors, typography, spacing, and component definitions.
If not: suggest `/design-system` first, or proceed with framework defaults.

Report:
```
UI GENERATION ENVIRONMENT
═════════════════════════
Framework:  {react/vue/svelte/angular}
Language:   {typescript/javascript}
CSS:        {tailwind/css-modules/styled/scss/plain}
Library:    {shadcn/chakra/mantine/antd/none}
Design system: {DESIGN.md present/absent}
Existing components: {N} found, patterns analyzed ✓
```

---

## Phase 2: Component Specification

Ask the user what to build:

> What component or page do you need? Describe:
> - What it displays (data shape, content)
> - What the user can do (interactions)
> - Any specific layout requirements

### Auto-detect component type

| User describes | Component type | Template |
|---------------|----------------|----------|
| "a form for..." | Form component | Inputs, validation, submit, error states |
| "a list of..." | List/Table component | Pagination, empty state, loading skeleton |
| "a dashboard..." | Page layout | Grid, cards, responsive sidebar |
| "a modal/dialog..." | Modal component | Overlay, focus trap, close on escape |
| "a navigation..." | Nav component | Responsive hamburger, active state |
| "a card for..." | Card component | Content slots, hover state, click handler |

### Define state matrix

For EVERY component, plan these states BEFORE writing code:

```
STATE MATRIX — {ComponentName}:
  Loading:  {skeleton or spinner — what does it look like?}
  Empty:    {no data — what message? CTA?}
  Error:    {failed to load — what can the user do?}
  Partial:  {some data loaded, some failed — how to handle?}
  Success:  {normal state with data}
  Overflow: {too much data — truncation? scroll? pagination?}
```

---

## Phase 3: Generate Component

### File structure per component

```
src/components/{ComponentName}/
├── {ComponentName}.{tsx|vue|svelte}    ← main component
├── {ComponentName}.test.{tsx|ts}       ← tests
├── {ComponentName}.module.css          ← styles (if CSS modules)
└── index.{ts|js}                       ← re-export
```

Match the project's existing structure. If components are in `src/components/`, put it there. If they're in `app/components/`, put it there. Never invent a new directory structure.

### Generation rules

1. **Match existing patterns exactly.** If the project uses `interface Props`, don't use `type Props`. If the project uses `className={styles.xxx}`, don't use Tailwind.

2. **Handle ALL states from the matrix.** Every component must render something meaningful for: loading, empty, error, and success states. No blank screens.

3. **Accessibility by default:**
   - All interactive elements are keyboard-navigable
   - Images have `alt` text
   - Form inputs have labels
   - Color is never the only indicator of state
   - Focus is visible

4. **Responsive by default:**
   - Use relative units (rem, %, vw) not fixed px for layout
   - Test at minimum 3 breakpoints mentally: mobile (375px), tablet (768px), desktop (1280px)
   - Stack on mobile, side-by-side on desktop (unless the design requires otherwise)

5. **Use design tokens from DESIGN.md:**
   - Colors: use token names, not hex values
   - Spacing: use scale values, not arbitrary numbers
   - Typography: use defined font sizes and weights

### Example output (React + Tailwind + TypeScript)

```tsx
interface UserCardProps {
  user: User | null;
  isLoading?: boolean;
  error?: Error | null;
  onEdit?: (user: User) => void;
}

export function UserCard({ user, isLoading, error, onEdit }: UserCardProps) {
  if (isLoading) {
    return <UserCardSkeleton />;
  }

  if (error) {
    return (
      <div role="alert" className="rounded-lg border border-red-200 bg-red-50 p-4">
        <p className="text-sm text-red-800">Failed to load user: {error.message}</p>
        <button onClick={() => window.location.reload()} className="mt-2 text-sm text-red-600 underline">
          Retry
        </button>
      </div>
    );
  }

  if (!user) {
    return (
      <div className="rounded-lg border border-neutral-200 bg-neutral-50 p-6 text-center">
        <p className="text-neutral-500">No user selected</p>
      </div>
    );
  }

  return (
    <div className="rounded-lg border border-neutral-200 bg-white p-4 shadow-sm">
      {/* ... success state */}
    </div>
  );
}
```

---

## Phase 4: Generate Tests

For each generated component, write tests covering:

1. **Renders in each state:** loading, empty, error, success
2. **User interactions:** click handlers fire, forms validate
3. **Accessibility:** can be navigated by keyboard, has correct ARIA attributes
4. **Responsive behavior:** (if testable — snapshot at different viewports)

Use the project's existing test framework (from `TEST_CMD` detection).

---

## Phase 5: Verify

```bash
# 1. Check component compiles
{BUILD_CMD or syntax check}

# 2. Run component tests
{TEST_CMD} -- --grep "{ComponentName}" 2>/dev/null || {TEST_CMD}

# 3. Verify imports resolve
```

Report:

```
UI GENERATION REPORT
════════════════════

Components generated: {N}
  {ComponentName} — {file path} — {states handled: loading/empty/error/success}

Tests generated: {M}
  {test file} — {K} test cases

Compile: {PASS/FAIL}
Tests: {PASS/FAIL — N/M passing}
Design system compliance: {YES — using tokens from DESIGN.md / NO — DESIGN.md absent}
Accessibility: {states with ARIA, keyboard nav, alt text}
```

Ask user:
- A) Generate more components
- B) Run `/design-review` to audit what we just built
- C) Done

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
