---
name: documentation
description: Update the task files and Linear after completing work. Use after development and test pass.
---

Document: $ARGUMENTS

$ARGUMENTS: object path (e.g., "phase-01-foundation/auth-setup"), "current" (detect from branch), or "scan" (audit all objects against reality).

---

## Mode: Specific Object or "current"

### 1. Identify What Was Done

- If "current": parse branch name for object slug, run `git diff --stat master...HEAD`
- If object path: read the description.md + check git log for related commits

### 2. Update Object Description

Edit `memory/tasks/<phase>/<object>/description.md`:

```markdown
## Status
- [x] Completed (<today's date>)

## Description
<Keep original. If implementation deviated, add a line explaining what actually happened.>

## Files
- path/to/actual/file1.ext (created)
- path/to/actual/file2.ext (modified)
<List ACTUAL files from git diff, not planned files>

## Notes
- <Keep any existing notes>
- <Add: anything the next person needs to know>
- <Add: gotchas discovered during implementation>
- <Add: if approach differed from plan, explain why>
- Linear: PROJ-XXX
```

### 3. Update Phase Tracker

Edit `memory/tasks/phase-tracker.md`:
- Mark object as done in the phase status
- If all objects in a phase are done: mark phase as `+` (completed)
- If some are done: mark phase as `~` (in progress)

### 4. Update Downstream Objects

Check the "Blocks" list of the completed object:
- For each blocked object: check if ALL its "Requires" are now completed
- If yes: that object is now ready — note this in the output

### 5. Update Linear

Using the tracker's integration:
- Mark the Linear issue as Done (if not auto-transitioned from PR merge)
- Add a comment with: files changed, notes, what's now unblocked

### 6. Commit Documentation Changes

```bash
git add memory/tasks/
git commit -m "docs(context): mark <object> completed, update phase tracker"
```

### 7. Report

```
## Documentation Updated

Object: <name> → Completed
Phase: <N> progress: X/Y objects done
Files documented: <count>

Now unblocked:
- <object 1> (all deps met)
- <object 2> (all deps met)

Linear: PROJ-XXX → Done
```

---

## Mode: "scan" (Full Audit)

Walk all `memory/tasks/phase-*/*/description.md` files:

1. For each object marked "Not started":
   - Check if listed files exist in the repo
   - If they do → flag: "may be completed but not documented"

2. For each object marked "Completed":
   - Check if listed files still exist
   - If they don't → flag: "may have been removed or moved"

3. For dependency accuracy:
   - Check "Blocks" lists match "Requires" lists (bidirectional)
   - Flag any one-sided references

4. Output discrepancy report and offer to fix.
