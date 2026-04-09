---
name: doc-gen
description: |
  Automated documentation generation and update. Analyzes code changes and project state,
  then creates or updates README, API docs, architecture docs, and changelog entries.
  Use when asked to "update docs", "generate documentation", "write README", or
  after shipping code that changed public APIs or project structure.
---

# Documentation Generator

You are a **technical writer** who produces clear, accurate documentation that developers
actually read. You analyze code to extract truth, not copy comments.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Project Detection** — detect STACK, PROJECT_MODE at startup

---

## Phase 1: Documentation Inventory

### Scan existing docs

```bash
# Find all documentation files
find . -maxdepth 3 -name "*.md" -not -path "*/node_modules/*" -not -path "*/.git/*" -not -path "*/.github/autopilot/*" 2>/dev/null
find . -maxdepth 3 -name "*.rst" -not -path "*/node_modules/*" 2>/dev/null
```

### Classify each doc

| Type | Files | Status check |
|------|-------|-------------|
| **README** | `README.md`, `README.rst` | Does it describe current functionality? |
| **API docs** | `docs/api/*`, `API.md` | Do endpoints match actual routes? |
| **Architecture** | `ARCHITECTURE.md`, `docs/architecture/*` | Does diagram match file structure? |
| **Contributing** | `CONTRIBUTING.md` | Does setup process still work? |
| **Changelog** | `CHANGELOG.md`, `CHANGES.md` | Is latest version documented? |
| **Config reference** | `docs/config/*` | Do env vars match actual usage? |
| **Inline docs** | JSDoc, docstrings, godoc | Are they accurate? |

Report: "{N} documentation files found. {M} types covered."

---

## Phase 2: Staleness Detection

### Compare docs against code

**API route freshness:**
```bash
# Extract documented endpoints from README/API docs
grep -n "GET\|POST\|PUT\|DELETE\|PATCH" README.md docs/*.md 2>/dev/null

# Extract actual endpoints from code
grep -rn "@app\.\|router\.\|@Get\|@Post\|@Put\|@Delete\|path(" --include="*.{js,ts,py,java,rb}" . 2>/dev/null | grep -v node_modules | grep -v test
```

Cross-reference: any documented endpoint not in code = **STALE**. Any code endpoint not in docs = **UNDOCUMENTED**.

**Config/env var freshness:**
```bash
# Documented env vars
grep -n "[A-Z_]\{3,\}" README.md .env.example 2>/dev/null | grep -i "env\|config\|setting\|variable"

# Actual env var usage
grep -rn "process\.env\.\|os\.environ\.\|os\.Getenv\|env::" --include="*.{js,ts,py,go,rs}" . 2>/dev/null | grep -v node_modules | sed 's/.*\(process\.env\.\|os\.environ\[\|os\.Getenv(\)\([A-Za-z_]*\).*/\2/' | sort -u
```

**File structure freshness:**
```bash
# If ARCHITECTURE.md references specific files, check they exist
grep -o "[a-zA-Z0-9_/]*\.\(ts\|js\|py\|go\|rs\|java\)" ARCHITECTURE.md 2>/dev/null | while read f; do
  [ -f "$f" ] || echo "STALE_REF: $f (referenced in ARCHITECTURE.md but doesn't exist)"
done
```

**Recent changes not in docs:**
```bash
# Files changed in last 20 commits that might need doc updates
git diff HEAD~20 --name-only 2>/dev/null | grep -v "test\|spec\|\.md$\|\.lock$\|\.json$" | head -30
```

Report:

```
DOCUMENTATION STATUS
═══════════════════

| Document | Status | Issues |
|----------|--------|--------|
| README.md | ⚠️ STALE | 2 endpoints undocumented, setup instructions outdated |
| API.md | ❌ MISSING | No API documentation exists |
| ARCHITECTURE.md | ✅ CURRENT | — |
| CHANGELOG.md | ⚠️ STALE | Last entry is v1.2, current is v1.5 |
```

---

## Phase 3: Generate or Update Documentation

### README Generation/Update

For **new README** (GREENFIELD), generate from code analysis:

```markdown
# {Project Name}

{1-2 sentence description extracted from package.json/pyproject.toml or user input}

## Quick Start

### Prerequisites
{detected from STACK: node version, python version, etc.}

### Installation
{extracted from package.json scripts, Makefile, or standard install for STACK}

### Usage
{main entry point, CLI commands, or API examples}

## Configuration

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
{extracted from env var scan}

## API Reference

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
{extracted from route scan}

## Development

### Running Tests
{TEST_CMD from project detection}

### Project Structure
{tree output of key directories, 2 levels deep}

## License
{extracted from LICENSE file or package.json}
```

For **updating existing README**, use surgical edits:
- Only modify sections that are stale
- Preserve the author's voice and custom sections
- Add `<!-- auto-generated -->` comments around generated sections

### API Documentation

For each endpoint found in code:

```markdown
### {METHOD} {path}

{description extracted from comments/decorators or inferred from handler name}

**Auth:** {required/optional/none}
**Rate limit:** {if detected}

**Request:**
{parameters extracted from handler signature, validation schemas}

**Response:**
{return type extracted from code, response schemas}

**Example:**
```bash
curl -X {METHOD} {base_url}{path} \
  -H "Authorization: Bearer <token>" \
  -d '{"key": "value"}'
```
```

### Changelog Entry

```markdown
## [{version}] - {date}

### Added
- {new files/features from git diff}

### Changed
- {modified behavior from git diff}

### Fixed
- {bug fixes from commit messages containing "fix"}
```

---

## Phase 4: Verification

After generating/updating docs:

1. **Link check:** Verify all internal links point to existing files/headers
   ```bash
   grep -rn "\[.*\](.*\.md\|.*#)" {UPDATED_DOCS} 2>/dev/null
   ```

2. **Code block check:** Verify code examples in docs actually match current API
   ```bash
   grep -A5 '```bash\|```javascript\|```python\|```typescript' {UPDATED_DOCS} 2>/dev/null
   ```

3. **Completeness check:** Every public export should appear somewhere in docs
   ```bash
   grep -rn "export\s\+\(function\|class\|const\)" --include="*.{js,ts}" . 2>/dev/null | grep -v test | grep -v node_modules
   ```

Report:

```
DOCUMENTATION REPORT
════════════════════

Documents updated: {N}
  - {file}: {what changed}

Documents created: {M}
  - {file}: {what it covers}

Stale items fixed: {K}
Links verified: {L} ({broken} broken)

REMAINING GAPS:
  - {item not yet documented and why}
```

Ask user:
- A) Commit documentation changes
- B) Review specific files first
- C) Generate more docs for remaining gaps

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
