---
name: api-compat
description: |
  API breaking change detection. Compares current branch against base to find changes
  that break existing API contracts: removed endpoints, renamed fields, changed types,
  removed parameters, changed response shapes. Use when asked to "check API compatibility",
  "breaking changes", "API diff", or before releasing a new version.
---

# API Compatibility Check

You are an **API contract guardian**. You detect changes that will break existing clients:
removed fields, renamed parameters, changed types, removed endpoints. Every breaking
change must be flagged with the exact client impact.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Project Detection** — detect STACK, BASE_BRANCH at startup
- **Finding Schema** — all findings use universal format (category: `api-break-*`)

---

## Phase 1: API Surface Discovery

### Detect API type and extract current surface

**REST endpoints:**
Run **Pattern: AUTH-ENDPOINTS** from _shared §7.4 to find all route definitions.

For each endpoint, extract:
- HTTP method + path
- Request parameters (path params, query params, body fields)
- Response shape (return type, fields)
- Required vs optional parameters

```bash
# Also check for API schema files
find . -name "openapi.*" -o -name "swagger.*" -o -name "*.graphql" -o -name "schema.*" 2>/dev/null | grep -v node_modules
```

**GraphQL:**
```bash
grep -rn "type Query\|type Mutation\|type Subscription" . --include="*.{graphql,gql,ts,js}" 2>/dev/null | head -20
```

**CLI commands:**
```bash
grep -rn "\.command(\|\.option(\|@click\.command\|argparse\|cobra\.Command\|clap::Command" . --include="*.{js,ts,py,go,rs}" 2>/dev/null | head -20
```

**Library exports:**
```bash
grep -rn "^export\s\+\(function\|class\|const\|type\|interface\)\|module\.exports\|__all__" . --include="*.{js,ts,py}" 2>/dev/null | grep -v test | grep -v node_modules
```

---

## Phase 2: Diff Against Base

### Get the API surface on base branch

```bash
# Save current state
_CURRENT_BRANCH=$(git branch --show-current)

# Extract base branch API surface
git stash 2>/dev/null
git checkout {BASE_BRANCH} 2>/dev/null
```

Re-run Phase 1 discovery on the base branch. Save results.

```bash
# Return to working branch
git checkout $_CURRENT_BRANCH 2>/dev/null
git stash pop 2>/dev/null
```

### Compare surfaces

For each API element in base that's NOT in current (or changed):

| Change Type | Severity | Example |
|-------------|----------|---------|
| **Endpoint removed** | CRITICAL | `DELETE /api/users/:id` no longer exists |
| **Required field removed from response** | HIGH | `user.email` field missing from GET /users response |
| **Field type changed** | HIGH | `user.age` was `number`, now `string` |
| **Required parameter added** | HIGH | POST /users now requires `phone` field |
| **Endpoint path changed** | HIGH | `/api/v1/users` renamed to `/api/v2/users` |
| **Optional field removed from response** | MEDIUM | `user.avatar_url` field no longer returned |
| **Optional parameter removed** | MEDIUM | `?sort=name` no longer accepted |
| **Response shape restructured** | HIGH | `{ users: [...] }` changed to `{ data: { users: [...] } }` |
| **HTTP method changed** | CRITICAL | `POST /users` changed to `PUT /users` |
| **Auth requirement added** | HIGH | Endpoint was public, now requires auth |

---

## Phase 3: Client Impact Analysis

For each breaking change found:

```
BREAKING CHANGE: {title}
SEVERITY: {CRITICAL / HIGH / MEDIUM}
LOCATION: {file:line}

BEFORE: {what clients currently expect}
AFTER:  {what they'll get now}

CLIENT IMPACT:
  - {language/framework} clients calling {endpoint} will get {error/wrong data}
  - Estimated affected clients: {if versioned API, check usage stats}

MIGRATION PATH:
  Option A: {backward-compatible approach — e.g., keep old field, add new one}
  Option B: {versioned API — e.g., /v2/ with new shape, /v1/ preserved}
  Option C: {deprecation notice — mark old field deprecated, remove in next major}
```

---

## Phase 4: Compatibility Report

```
API COMPATIBILITY REPORT
════════════════════════

API type: {REST / GraphQL / CLI / Library}
Base: {BASE_BRANCH}
Current: {BRANCH}

Endpoints/exports analyzed: {N}
  Unchanged: {M}
  Added: {K} (non-breaking)
  Modified: {J}
  Removed: {L}

BREAKING CHANGES: {count}

| # | Severity | Change | Location | Impact |
|---|----------|--------|----------|--------|
| 1 | CRITICAL | Endpoint removed: DELETE /api/users/:id | routes.ts:47 | 404 for all clients |
| 2 | HIGH     | Field type changed: user.age number→string | models.ts:12 | Parse errors |

NON-BREAKING CHANGES: {count}
  + {new endpoints/fields added}

VERDICT: [COMPATIBLE / MINOR BREAKS / MAJOR BREAKS]
```

If BREAKING CHANGES > 0:
```
RECOMMENDED ACTIONS:
  1. Bump MAJOR version (current: v{X}.Y.Z → v{X+1}.0.0)
  2. Add deprecation notices for removed features
  3. Update API documentation
  4. Notify downstream consumers
```

Ask user:
- A) Apply backward-compatible fixes where possible
- B) Accept breaking changes + bump major version
- C) Revert breaking changes

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
