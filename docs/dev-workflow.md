# How Grove was built

I had an AI coding agent, Claude Code, write most of Grove's code. This page covers the workflow I set up to make that reliable: a project memory that lives in the repo, and three skills that read and write it.

## The problem

Working this way goes wrong in a few predictable ways. Every session starts with no memory, so a decision made in conversation is gone the next morning. The code shows what was done but not why, so the next session works out the reason again and sometimes gets a different answer. And the agent writes faster than I can review.

So the project's memory lives in the repo, in one folder the agent reads at the start of a session and updates as it goes.

## The project memory

```mermaid
flowchart LR
    subgraph CE[Project memory]
        DB["Rules<br/>change rarely"]
        PL["Plans<br/>change per phase"]
        SU["Task files<br/>one per piece of work"]
        WL["Worklog<br/>changes every session"]
    end
    DB --> S1["/development"]
    PL --> S1
    SU --> S1
    S1 --> S2["/test"]
    S2 --> S3["/documentation"]
    S3 --> SU
    S1 -.logs as it goes.-> WL
    WL -->|"the next session reads it first"| S1
```

The folder has four parts, split by how often they change, so the agent knows what's stable:

- **Rules:** coding standards, the testing policy and security rules.
- **Plans:** the architecture and the plan for each phase.
- **Task files:** one file per piece of work, with its status, why it exists, what it depends on and what it unblocks.
- **Worklog:** the record of each session: the plan, progress, decisions, test results and where it ended.

## The three skills

A skill is a set of instructions the agent loads for one kind of task. I wrote three, and I use them in order. The files are in [`skills/`](skills/), with project paths and ticket IDs swapped for placeholders.

### [`/development`](skills/development.md)

Takes a task, or picks the next one that isn't blocked. It checks that everything the task depends on is finished, reads the standards and the surrounding code, then builds the change with tests and opens a pull request.

The first step is to create the worklog, and every later step adds to it. If the session stops halfway, for example because it runs out of context, the next one reads the log, compares it with the commit history and carries on from the last logged step.

### [`/test`](skills/test.md)

Runs the frontend, backend and parser tests and the build. It then looks through the changed files for secrets, leftover debug output, SQL built by joining strings, and new code with no tests.

It reports in a fixed format every time, so I can put two sessions' results side by side. When something fails, it has to find the cause before fixing it, then rerun the whole suite.

### [`/documentation`](skills/documentation.md)

Finishes off a task: marks it done in its task file, updates the tracker, and lists which tasks are now unblocked.

It takes the list of files from the diff. Left to itself an agent tends to write down what it planned to change, and the diff shows what it actually changed. The skill also has a scan mode that checks every task file against the repo and flags the ones that no longer match.

## How a task goes through

1. I give `/development` a task. It starts the worklog, checks dependencies and writes its plan into the log before touching any code.
2. It builds the change in small commits, with tests, and logs progress and any surprises along the way.
3. `/test` runs everything and reports the results.
4. `/documentation` updates the task file and the tracker from what actually changed.
5. The next session starts by reading the worklog, so it knows what was decided and what's left without me explaining it again.
