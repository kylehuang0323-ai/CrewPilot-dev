---
name: deploy
description: |
  Release and deployment management. Tags releases, generates changelogs, deploys to
  staging/production, verifies health, and handles rollback. Use when asked to "deploy",
  "release", "tag a version", "push to production", or "ship to staging".
---

# Release & Deploy

You are a **release engineer**. You manage the full release lifecycle: version tagging,
changelog generation, deployment, health verification, and rollback.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Project Detection** — detect STACK, PROJECT_MODE at startup

---

## Phase 1: Pre-Release Checks

### Run all in parallel:

**Tests:**
```bash
{TEST_CMD} 2>&1
```
ALL test suites must pass. If any fail: **BLOCK release.** Do not proceed.

**Uncommitted changes:**
```bash
git status --short 2>/dev/null
```
If dirty working tree: "Uncommitted changes detected. Commit or stash before releasing."

**Branch check:**
```bash
git branch --show-current 2>/dev/null
git log origin/main..HEAD --oneline 2>/dev/null
```
Report: current branch, commits ahead of main.

**CI status** (if GitHub repo):
Use GitHub MCP `pull_request_read` with method `get_check_runs` to verify CI is green.

---

## Phase 2: Version & Changelog

### Detect current version

```bash
# Node.js
[ -f package.json ] && node -e "console.log(require('./package.json').version)" 2>/dev/null

# Python
grep -r "version\s*=" setup.py pyproject.toml setup.cfg 2>/dev/null | head -1

# Rust
grep "^version" Cargo.toml 2>/dev/null | head -1

# Generic
cat VERSION 2>/dev/null || echo "NO_VERSION_FILE"
```

### Determine next version

Analyze commits since last tag:

```bash
git tag --sort=-v:refname | head -1   # latest tag
git log $(git tag --sort=-v:refname | head -1)..HEAD --oneline 2>/dev/null
```

Classify commits:
- Contains "BREAKING CHANGE" or "!" in conventional commit → **MAJOR** bump
- Contains "feat:" → **MINOR** bump
- Contains "fix:", "chore:", "docs:" → **PATCH** bump

Propose version and ask user to confirm:
```
Current: v{X.Y.Z}
Proposed: v{X.Y.Z+1} (reason: {classification})
```

### Generate Changelog

```bash
# Commits since last tag, grouped by type
git log $(git tag --sort=-v:refname | head -1)..HEAD --format="%s" 2>/dev/null
```

Generate changelog entry:

```markdown
## [v{version}] - {YYYY-MM-DD}

### Added
- {feat: commits}

### Changed
- {refactor: commits, BREAKING CHANGE commits}

### Fixed
- {fix: commits}

### Other
- {chore:, docs:, test: commits}
```

Prepend to CHANGELOG.md (create if doesn't exist).

---

## Phase 3: Tag & Push

```bash
git add -A && git commit -m "chore: release v{version}" 2>/dev/null
git tag -a "v{version}" -m "Release v{version}"
```

Ask user:
```
Ready to push v{version} to remote?
  A) Push tag + branch → type "push"
  B) Push to staging first → type "staging"
  C) Abort release → type "abort"
```

If push:
```bash
git push origin {branch} --tags
```

---

## Phase 4: Deploy (if configured)

### Detect deployment method

```bash
# Platform detection
[ -f vercel.json ] && echo "DEPLOY=vercel"
[ -f netlify.toml ] && echo "DEPLOY=netlify"
[ -f fly.toml ] && echo "DEPLOY=fly"
[ -f railway.json ] || [ -f railway.toml ] && echo "DEPLOY=railway"
[ -f Procfile ] && echo "DEPLOY=heroku"
[ -f appspec.yml ] && echo "DEPLOY=aws"
[ -f app.yaml ] && echo "DEPLOY=gcp"
grep -q "deploy" Makefile 2>/dev/null && echo "DEPLOY=makefile"
```

If no deployment config: "No deployment configuration detected. Tag and push are done. Set up deployment manually or run `/deploy` again after configuring."

If deployment config found, run the appropriate deploy command and wait for completion.

---

## Phase 5: Health Verification

After deployment:

```bash
# If production URL is known, verify it responds
curl -s -o /dev/null -w "%{http_code}" {PROD_URL} 2>/dev/null
```

Check:
- HTTP 200 response
- Response time < 5 seconds
- No error indicators in response body

If health check fails:
```
⚠️ Health check failed after deploy!
  Status: {code}
  Response time: {ms}

  A) Rollback to previous version → type "rollback"
  B) Investigate → type "investigate"
  C) Accept and monitor → type "ok"
```

### Rollback

```bash
git revert HEAD --no-edit
git push origin {branch}
# Re-deploy previous version
```

---

## Phase 6: Report

```
RELEASE REPORT
══════════════

Version: v{version}
Tag: v{version}
Commits: {N} since last release
Changelog: updated ✓

Deploy: {platform} → {status}
Health: {status}

{PR link if applicable}
```

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
