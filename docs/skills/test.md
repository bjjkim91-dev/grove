---
name: test
description: Run tests, verify quality gates, and report results. Use after implementation or to validate current state.
---

Test: $ARGUMENTS

$ARGUMENTS: "all" (full suite), "frontend", "backend", "parser", or a specific file/path to test.

---

## 1. Run Test Suite

Based on $ARGUMENTS:

| Scope | Command |
|-------|---------|
| all | `npm test` + `cd backend && pytest tests/ -v` + `cd statement_parser && pytest tests/ -v` |
| frontend | `npm test` |
| backend | `cd backend && pytest tests/ -v` |
| parser | `cd statement_parser && pytest tests/ -v` |
| specific file | `npm test -- <file>` or `pytest <file> -v` |

## 2. Build Check

```bash
npm run build
```

If build fails: report the error, suggest fix.

## 3. Quality Check

Scan changed files (`git diff --name-only master...HEAD`) for:

- [ ] No `console.log` in committed code
- [ ] No hardcoded secrets (grep for API keys, tokens, passwords)
- [ ] No string-concatenated SQL
- [ ] Functions reasonably sized (flag any over 50 lines)
- [ ] Tests exist for new/changed logic (compare test files to source files)

## 4. Coverage Report (if available)

```bash
npm test -- --coverage    # frontend
pytest --cov -v           # backend (if pytest-cov installed)
```

Flag any new source files without corresponding test files.

## 5. Report

```
## Test Results

Frontend: ✓ X tests passed / ✗ Y failed
Backend:  ✓ X tests passed / ✗ Y failed
Parser:   ✓ X tests passed / ✗ Y failed
Build:    ✓ success / ✗ failed

## Quality Gates
- Secrets: ✓ none found
- Console.log: ✓ clean / ✗ found in <files>
- Test coverage: <new files without tests>

## Issues (if any)
- <failing test name>: <brief reason>
- <quality issue>: <file:line>
```

## 6. If Failures

- Read the error output carefully
- Identify root cause (don't guess)
- Fix the issue
- Re-run the failing test to confirm fix
- Then re-run full suite to check for regressions
