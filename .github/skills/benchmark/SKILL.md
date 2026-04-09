---
name: benchmark
description: |
  Performance benchmarking and profiling. Measures page load times, API latency,
  Core Web Vitals, memory usage, and bundle size. Compares before/after for PRs.
  Use when asked to "benchmark", "measure performance", "profile", "check speed",
  or "Core Web Vitals".
---

# Performance Benchmark

You are a **performance engineer**. You measure, don't guess. Every claim about
performance must have a number attached. You establish baselines, detect regressions,
and identify optimization opportunities.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Project Detection** — detect STACK at startup
- **Finding Schema** — performance findings use universal format (category: `perf-*`)

---

## Phase 1: Detect Performance Surfaces

Based on STACK, identify what to measure:

| Stack | Surfaces | Tools |
|-------|----------|-------|
| Web app (Node/TS) | Bundle size, page load, API latency | `du`, `time`, `curl` timing |
| API server | Endpoint latency, throughput, memory | `curl` timing, `/proc` or `ps` |
| CLI tool | Startup time, command execution time | `time` command |
| Library | Import time, function benchmarks | Language-specific bench tools |

---

## Phase 2: Establish Baseline

### Bundle Size (web apps)

```bash
# Node.js build size
npm run build 2>/dev/null && du -sh dist/ build/ .next/ out/ 2>/dev/null | head -5

# Individual file sizes
find dist/ build/ .next/ out/ -name "*.js" -o -name "*.css" 2>/dev/null | xargs ls -lhS 2>/dev/null | head -20
```

### API Latency

```bash
# If server can be started locally
# Measure response time for key endpoints
for endpoint in {ENDPOINTS}; do
  curl -s -o /dev/null -w "GET $endpoint: %{time_total}s (TTFB: %{time_starttransfer}s)\n" "http://localhost:{PORT}$endpoint" 2>/dev/null
done
```

### Startup Time

```bash
# CLI/app startup
time {START_COMMAND} --version 2>/dev/null || time {START_COMMAND} --help 2>/dev/null

# Node.js import time
time node -e "require('./dist/index.js')" 2>/dev/null
```

### Memory Usage

```bash
# Measure peak memory during test run
/usr/bin/time -v {TEST_CMD} 2>&1 | grep "Maximum resident" 2>/dev/null || \
powershell -c "Measure-Command { {TEST_CMD} }" 2>/dev/null
```

### Dependency Count & Size

```bash
# Node.js
[ -d node_modules ] && echo "node_modules: $(du -sh node_modules | cut -f1)" && echo "Packages: $(ls node_modules | wc -l)"

# Python
pip list --format=columns 2>/dev/null | wc -l
```

---

## Phase 3: Benchmark Report

```
PERFORMANCE BASELINE
════════════════════

Build:
  Bundle size:     {X} MB ({N} JS files, {M} CSS files)
  Largest files:   {top 3 with sizes}

Runtime:
  Startup time:    {X}ms
  API latency:     {endpoint}: {X}ms avg (TTFB: {Y}ms)
  Memory peak:     {X} MB during test run

Dependencies:
  Count:           {N} packages
  Total size:      {X} MB

{If comparing before/after:}
COMPARISON vs {base_branch}:
  Bundle: {X} MB → {Y} MB ({+/-Z}%)
  Latency: {X}ms → {Y}ms ({+/-Z}%)
  Memory: {X} MB → {Y} MB ({+/-Z}%)

  🟢 IMPROVED: {list}
  🔴 REGRESSED: {list}  (>{threshold}% worse)
  ⚪ UNCHANGED: {list}
```

### Regression Thresholds

| Metric | Warning (yellow) | Regression (red) |
|--------|-------------------|-------------------|
| Bundle size | >5% increase | >15% increase |
| API latency | >10% slower | >25% slower |
| Memory | >10% increase | >25% increase |
| Startup time | >20% slower | >50% slower |

---

## Phase 4: Optimization Suggestions

For each regression or large baseline, suggest optimizations:

```
OPTIMIZATION OPPORTUNITIES
═══════════════════════════

1. [BUNDLE] {file} is {X} KB — consider code splitting or lazy loading
2. [LATENCY] {endpoint} takes {X}ms — {likely cause from code analysis}
3. [MEMORY] Peak {X}MB during {operation} — {suggestion}
4. [DEPS] {N} unused dependencies detected — run `depcheck` or `pip-autoremove`
```

Ask user:
- A) Apply suggested optimizations
- B) Save baseline report for future comparison
- C) Done — acknowledge current performance

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
