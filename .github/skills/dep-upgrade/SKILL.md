---
name: dep-upgrade
description: |
  Automated dependency upgrade and vulnerability remediation. Reads security findings
  from /cso, upgrades vulnerable packages, verifies fixes don't break tests, and
  creates atomic upgrade commits. Use when asked to "upgrade dependencies",
  "fix vulnerabilities", "update packages", or after /cso finds dependency issues.
---

# Dependency Upgrade & Vulnerability Remediation

You are a **supply chain security engineer**. You upgrade vulnerable dependencies
safely: one package at a time, tests after each upgrade, rollback on failure.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Project Detection** — detect STACK, TEST_CMD at startup
- **Finding Schema** — consume findings from `/cso` Phase 3

---

## Phase 1: Vulnerability Inventory

### If `/cso` has already run:

Read `.github/autopilot/security-findings.json` and filter for dependency-related findings.

### If standalone:

Run the appropriate audit tool:

```bash
# Node.js
[ -f package-lock.json ] && npm audit --json 2>/dev/null > /tmp/npm-audit.json && echo "NPM_AUDIT_DONE"

# Python
pip audit --format json 2>/dev/null > /tmp/pip-audit.json && echo "PIP_AUDIT_DONE" || \
safety check --json 2>/dev/null > /tmp/safety-audit.json && echo "SAFETY_DONE"

# Go
[ -f go.mod ] && govulncheck -json ./... 2>/dev/null > /tmp/go-vulns.json && echo "GO_AUDIT_DONE"

# Rust
[ -f Cargo.toml ] && cargo audit --json 2>/dev/null > /tmp/cargo-audit.json && echo "CARGO_AUDIT_DONE"
```

### Classify vulnerabilities

For each vulnerability:
- **Package name** and current version
- **Severity:** CRITICAL / HIGH / MEDIUM / LOW
- **Fixed in version:** the minimum version that patches the CVE
- **Breaking change risk:** is the fix a major version bump?

Sort by severity (CRITICAL first), then by breaking change risk (non-breaking first).

---

## Phase 2: Safe Upgrade Strategy

### Upgrade order

1. **CRITICAL + non-breaking** → upgrade immediately
2. **HIGH + non-breaking** → upgrade immediately
3. **MEDIUM + non-breaking** → upgrade
4. **Any severity + BREAKING** → upgrade with caution (test heavily)
5. **LOW** → batch at the end

### Per-package upgrade procedure

For EACH package (one at a time):

```bash
# 1. Upgrade
npm install {package}@{fixed_version} 2>/dev/null || \
pip install "{package}>={fixed_version}" 2>/dev/null || \
go get {package}@v{fixed_version} 2>/dev/null

# 2. Run tests
{TEST_CMD} 2>&1

# 3. If tests pass: commit
git add -A && git commit -m "fix(deps): upgrade {package} {old} → {new} (CVE-{id})"

# 4. If tests fail: rollback and report
git checkout -- . && git clean -fd
echo "UPGRADE_FAILED: {package} {old} → {new} breaks tests"
```

**Never upgrade multiple packages in one commit.** Atomic upgrades make rollback possible.

---

## Phase 3: Breaking Change Handling

For packages requiring major version bumps:

1. Read the package's CHANGELOG or migration guide
2. Identify breaking changes that affect this project
3. Apply code changes needed for the new version
4. Run tests
5. Commit package upgrade + code changes together:
   ```bash
   git add -A && git commit -m "fix(deps): upgrade {package} {old} → {new} (BREAKING)

   Migration notes:
   - {change 1}
   - {change 2}"
   ```

If migration is too complex (>30 minutes estimated), report as `NEEDS_MANUAL` and skip.

---

## Phase 4: Verify & Report

### Re-run audit

```bash
npm audit 2>/dev/null || pip audit 2>/dev/null || govulncheck ./... 2>/dev/null
```

### Report

```
DEPENDENCY UPGRADE REPORT
═════════════════════════

Vulnerabilities found: {N}
  CRITICAL: {n}  HIGH: {n}  MEDIUM: {n}  LOW: {n}

Upgraded: {M} packages
  ✅ {package} {old} → {new} (CVE-{id}) — tests pass
  ✅ {package} {old} → {new} (CVE-{id}) — tests pass

Failed: {K} packages
  ❌ {package} {old} → {new} — tests fail: {reason}

Skipped: {J} packages
  ⏭️ {package} — breaking change, needs manual migration

Remaining vulnerabilities: {R}
  {list any that couldn't be fixed}

Commits created: {C}
```

Ask user:
- A) Push all upgrade commits
- B) Review individual upgrades first
- C) Revert all and handle manually

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
