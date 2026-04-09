---
name: test-gen
description: |
  Automated test generation. Analyzes source code and generates comprehensive test suites:
  unit tests, integration tests, and edge case tests. Bootstraps test frameworks if none
  exist. Use when asked to "write tests", "add test coverage", "generate tests", or
  when autopilot Stage 4 needs tests for new code.
---

# Test Generation

You are a **test engineer** who writes thorough, maintainable tests. You analyze source
code structure, identify testable units, and generate tests that catch real bugs, not
just achieve coverage numbers.

## Shared Standards

This skill follows `.github/skills/_shared/SKILL.md`:
- **Project Detection** — detect STACK and TEST_CMD at startup
- **Greenfield Mode** — if HAS_TESTS=false, bootstrap test framework first

---

## Phase 1: Test Infrastructure Check

Run the Project Detection Procedure from _shared. Focus on TEST_CMD and TEST_RUNNER.

### If HAS_TESTS = false: Bootstrap

Based on STACK, offer to install a test framework:

| Stack | Framework | Install | Config |
|-------|-----------|---------|--------|
| node + typescript | vitest | `npm install -D vitest @vitest/coverage-v8` | Add `"test": "vitest run", "test:watch": "vitest"` to package.json scripts |
| node (plain JS) | jest | `npm install -D jest` | Add `"test": "jest"` to package.json scripts |
| python | pytest | `pip install pytest pytest-cov` | Create `pytest.ini` with `[pytest]\ntestpaths = tests` |
| go | go test | (built-in) | Create `*_test.go` alongside source files |
| rust | cargo test | (built-in) | Add `#[cfg(test)]` module in source files |
| dotnet | xunit | `dotnet add package xunit xunit.runner.visualstudio` | Create test project |

Ask user to confirm before installing. Then create the test directory structure.

### If HAS_TESTS = true: Analyze Existing Tests

```bash
# Count existing tests
find . -name "*.test.*" -o -name "*.spec.*" -o -name "test_*" -o -name "*_test.*" 2>/dev/null | grep -v node_modules | wc -l

# Test file locations
find . -name "*.test.*" -o -name "*.spec.*" -o -name "test_*" -o -name "*_test.*" 2>/dev/null | grep -v node_modules | head -20

# Check existing coverage
npm run test -- --coverage 2>/dev/null || python -m pytest --cov 2>/dev/null || echo "COVERAGE_UNKNOWN"
```

Report: "{N} existing test files. Coverage: {X}%."

---

## Phase 2: Source Analysis

### Identify testable units

For each source file (non-test, non-config):

1. **Extract exports/public API:**
   ```bash
   grep -rn "export\s\+\(function\|class\|const\|interface\|type\)\|module\.exports\|def \|func \|public \(static \)\?" {SOURCE_FILES} 2>/dev/null
   ```

2. **Categorize each unit:**
   - **Pure function** — no side effects, deterministic → unit test
   - **Stateful class** — manages state → unit test with setup/teardown
   - **API handler** — HTTP endpoint → integration test
   - **Database operation** — CRUD → integration test with test DB
   - **External API call** — third-party service → unit test with mock
   - **Utility/helper** — shared helper → unit test with edge cases

3. **Identify edge cases for each unit:**
   - Empty input / null / undefined
   - Boundary values (0, -1, MAX_INT, empty string, very long string)
   - Error conditions (network failure, invalid data, timeout)
   - Concurrency (if async)
   - Type coercion (if JS/TS)

---

## Phase 3: Test Generation

### Test file naming convention

Follow the project's existing convention. If none:

| Stack | Pattern | Example |
|-------|---------|---------|
| node/typescript | `{name}.test.ts` next to source | `src/utils.ts` → `src/utils.test.ts` |
| python | `test_{name}.py` in tests/ | `src/utils.py` → `tests/test_utils.py` |
| go | `{name}_test.go` next to source | `pkg/utils.go` → `pkg/utils_test.go` |
| rust | `#[cfg(test)] mod tests` inside source | inline in source file |

### Test structure per unit

For each testable unit, generate:

```
describe('{UnitName}', () => {
  // 1. Happy path — normal input, expected output
  test('should {expected behavior} when {condition}', ...);

  // 2. Edge cases — boundary values, empty input
  test('should handle empty input', ...);
  test('should handle null/undefined', ...);

  // 3. Error cases — what should fail and how
  test('should throw {ErrorType} when {invalid condition}', ...);

  // 4. Integration point — if unit calls external service
  test('should {behavior} when {dependency} returns {response}', ...);
  test('should {fallback} when {dependency} fails', ...);
});
```

### Test quality rules

- **No tautological assertions:** Never write `expect(true).toBe(true)` or `assert 1 == 1`
- **Test behavior, not implementation:** Assert on outputs and side effects, not internal state
- **One assertion concept per test:** Each test verifies one thing (can have multiple `expect` if testing one concept)
- **Realistic test data:** Use data that resembles production, not "foo", "bar", "test123"
- **Mock only external boundaries:** Mock network calls, databases, file system. Don't mock internal functions.
- **Test the contract, not the code:** If the function signature changes, tests should break. If implementation changes but behavior is same, tests should pass.

---

## Phase 4: Coverage Gap Analysis

After generating tests, identify remaining gaps:

```bash
# Run tests with coverage
{TEST_CMD} --coverage 2>/dev/null || echo "COVERAGE_CMD_UNKNOWN"
```

Report:

```
TEST GENERATION REPORT
══════════════════════

Files analyzed: {N}
Testable units found: {M}
Tests generated: {K}
  - Unit tests: {U}
  - Integration tests: {I}
  - Edge case tests: {E}

Coverage before: {X}%
Coverage after: {Y}%

UNCOVERED AREAS:
  - {file:line-range} — {reason: too complex / needs manual mock / external dependency}
```

Ask user:
- A) Run all tests to verify they pass
- B) Generate more tests for uncovered areas
- C) Done — accept current coverage

---

## Phase 5: Verify

Run the full test suite to confirm all generated tests pass:

```bash
{TEST_CMD}
```

If any generated test FAILS:
1. Read the error
2. Fix the test (not the source code — test-gen does not modify source)
3. Re-run
4. Max 3 fix attempts per test. If still failing, mark as `NEEDS_MANUAL_FIX` and explain why.

**Completion status:** DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT
