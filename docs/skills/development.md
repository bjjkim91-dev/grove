---
name: development
description: Full development skill — pick up a task, check dependencies, implement with tests, commit, and open PR. Use when starting or continuing any implementation work.
---

Develop: $ARGUMENTS

$ARGUMENTS: object path (e.g., "phase-01-foundation/auth-setup"), Linear ticket (e.g., "PROJ-42"), or "next" to pick the highest-priority unblocked task.

---

## 0. Initialize Work Log

**This step is mandatory and must happen FIRST, before any other work.**

Create a work log file at `memory/worklog/PROJ-<ticket>.md` (create the `worklog/` directory if it doesn't exist):

```markdown
# PROJ-<ticket>: <title>

- **Started**: <date and time>
- **Branch**: <branch name>
- **Status**: in-progress
- **Linear**: PROJ-<ticket>

## Plan
<filled in after step 3 — what will be built, approach, key decisions>

## Progress
<append entries as work proceeds — each entry is a timestamped checkpoint>

## Files Changed
<updated after each commit>

## Decisions & Notes
<anything the next session needs to know — gotchas, deviations from plan, blockers>

## Outcome
<filled in at the end — what was completed, what's left, what's unblocked>
```

**Update rule**: Write to this file at every numbered step below. Each progress entry should be a short line:
```
- [HH:MM] Step N — what happened (e.g., "Step 5 — wrote the upload handler, 3 tests passing")
```

If continuing work from a previous session, read the existing worklog first to pick up where it left off.

---

## 1. Pick Up Task

- If "next": scan `memory/tasks/phase-*/*/description.md` — find objects where status is not completed AND all "Requires" items are completed. Pick the one on the critical path.
- If object path: read `memory/tasks/<path>/description.md`
- If Linear ticket: match ticket to object via Notes section

**Log**: Update worklog with ticket title and which task was selected.

## 2. Check Dependencies

For each item in "Requires":
- Read that object's description.md → verify status is completed
- If blocked: report what's missing and STOP

**Log**: Update worklog with dependency check results.

## 3. Load Context

Read in this order:
1. The object's `description.md` — what to build
2. `memory/rules/code-quality.md` — coding rules
3. `memory/rules/security.md` — if touching auth/data/encryption
4. Existing code in the area — identify patterns to follow
5. If description is a stub ("Pending"): read `memory/plans/phase-XX-*.md` and detail the stub first

**Log**: Update worklog Plan section with the implementation approach, key files to create/modify, and any decisions made.

## 4. Create Branch

```bash
git checkout master && git pull
git checkout -b <type>/PROJ-<ticket>-<slug>
```

**Log**: Update worklog with branch name.

## 5. Implement

1. Write tests first (preferred) or alongside
2. Write implementation following code-quality standards
3. Run tests after each significant change
4. Commit after each logical step: `type(scope): summary`
5. Self-review: verify imports exist, no leftover debug code, no secrets

Rules:
- Functions: target 30 lines, max 4 params
- Files: target 300 lines
- No dead code, no console.log, no magic numbers
- Parameterized queries only (no string concat SQL)
- Validate at boundaries, trust internal code
- One PR should be under 400 lines changed — split if larger

**Log**: After each commit, append to worklog:
- Progress entry with what was done
- Update Files Changed section with new/modified files
- Update Decisions & Notes if any deviations from plan or gotchas discovered

## 6. Final Check

Before considering done:
- [ ] All tests pass (`npm test`, `pytest` where relevant)
- [ ] `npm run build` succeeds
- [ ] No secrets in diff
- [ ] Commits use conventional format
- [ ] PR will be under 400 lines

**Log**: Update worklog with test results and check outcomes.

## 7. Open PR

```
Title: type(scope): summary
Body:
  ## Summary
  - What and why (1-3 bullets)
  - Linear: PROJ-XXX

  ## Test Plan
  - [ ] Tests added and passing
  - [ ] Manual verification (if UI)

  ## Context
  Object: memory/tasks/<phase>/<object>/description.md
```

**Log**: Update worklog with PR URL.

## 8. Hand Off

After PR is open, invoke `/documentation` to update the task files and Linear.

**Log**: Update worklog:
- Set Status to `completed` (or `partial — <what's left>` if session is ending early)
- Fill in Outcome section with what was completed, what's unblocked
- Commit the worklog: `docs(worklog): PROJ-<ticket> session log`

---

## Session Recovery

If a session ends unexpectedly (token limit, crash, user stops):
- The worklog at `memory/worklog/PROJ-<ticket>.md` preserves all progress
- Next session can read it to understand: what was planned, what was done, what's left
- Check `git log` against the worklog to reconcile committed vs. uncommitted work
- Continue from the last logged step rather than starting over
