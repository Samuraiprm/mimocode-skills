---
name: verification-loop
description: Comprehensive verification system. Run after features, before PRs, after refactoring.
metadata:
  origin: adapted from ECC
---

## When to Use

Use this skill when:
- After completing a feature or significant code change
- Before creating a PR
- After refactoring
- When you want to ensure quality gates pass

## Verification Phases

Choose the command used by the project for each applicable phase. Run it directly and check its exit status before summarizing its output. Mark unavailable checks as skipped. STOP and fix if any phase fails.

### Phase 1: Build Verification

```bash
# Detect and run the build command
npm run build
# or
pnpm build
# or
cargo build
# or
go build ./...
```

If build fails → STOP and fix before continuing.

### Phase 2: Type Check

```bash
# TypeScript
npx tsc --noEmit

# Python
pyright .

# Rust
cargo check
```

Report all type errors. Fix critical ones before continuing.

### Phase 3: Lint Check

```bash
# JavaScript/TypeScript
npm run lint

# Python
ruff check .

# Go
golangci-lint run
```

### Phase 4: Test Suite

```bash
# Run tests
npm run test

# With coverage
npm run test -- --coverage
```

Report:
- Total tests: X
- Passed: X
- Failed: X
- Coverage: X% (if available)

### Phase 5: Security Quick Scan

```bash
# Check for hardcoded secrets
rg -l "sk-" -g "*.ts" -g "*.js" -g "*.py" .
rg -l "api_key|password|secret" -g "*.ts" -g "*.js" .

# Check for debug leftovers
rg -l "console\.log|print\(" -g "*.ts" -g "*.tsx" .
```

For these searches, exit 0 identifies files to inspect, 1 means no matches, and 2 means the search failed. Report locations without copying secret values.

### Phase 6: Diff Review

```bash
git diff --stat
git diff --name-only
```

Verify:
- No unintended files changed
- No secrets or credentials in diff
- Changes match the stated goal

## Output

```
VERIFICATION REPORT
════════════════════════════════════════
Build:           PASS | FAIL
Type check:      PASS | FAIL (N errors)
Lint:            PASS | FAIL (N issues)
Tests:           PASS | FAIL (N/N passed)
Security:        CLEAN | ISSUES FOUND
Diff:            CLEAN | CONCERNS
════════════════════════════════════════
Overall:         PASS | FAIL
Action required: [list of fixes needed]
════════════════════════════════════════
```
