<p align="center">
  <img src="docs/images/mascot.png" width="96" alt="Grove's squirrel mascot" />
</p>

<h1 align="center">Grove</h1>

<p align="center">
  <b>Upload your Canadian bank statements. See where your money goes, and when you could retire.</b><br/>
  A retirement planner that works from your statements alone.
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#how-the-ai-is-used">How the AI is used</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#how-it-was-built">How it was built</a>
</p>

<p align="center">
  <img src="docs/images/overview.jpg" alt="Grove's Overview page with a retirement date" width="900" />
</p>

## Why I built it

Most planning tools ask you to type in a budget, and most people don't know theirs. They do have bank statements.

Grove reads the PDFs and sorts each line into a category. Then it works out what a typical month looks like and when your investments could pay for it. A small coach called Peanut sums it up in a sentence. Code works out every number. The AI only puts the numbers into words.

This repo is an overview of the project: what the app does, how it works, and the skills I wrote to build it with an AI coding agent. The source code is private. I built Grove with a friend. Everything shown is made-up data.

## What it does

Most screens come from one made-up account with a year of statements. A few come from the app's built-in sample account, so their numbers are different.

### 1. Reads your statements

You upload the PDFs your bank already gives you. Grove reads chequing and credit-card statements from TD, RBC, CIBC, BMO, Scotiabank and National Bank, and turns every line into a transaction with a date, a merchant, an amount and a category.

Here is part of one made-up statement, and what Grove read from it:

<img src="docs/images/statement-parsed.jpg" alt="Lines from a statement next to the transactions and categories Grove reads from them" width="900" />

Anything it can't sort is flagged for you to check, and it remembers your corrections. A year of statements becomes one list you can search:

<img src="docs/images/transactions.jpg" alt="Transactions page listing every statement line with its category" width="900" />

### 2. Shows where the money goes

The monthly review puts the latest month next to your usual month, category by category, so you can see what changed. Peanut tells you in plain words where the money went.

<img src="docs/images/monthly-review.jpg" alt="Monthly review with each category compared with a usual month" width="700" />

The Across months chart shows the whole year at once: take-home pay, spending, and what was left to invest.

<img src="docs/images/across-months.jpg" alt="Across months chart of take-home, spending and what was left" width="900" />

### 3. Builds a profile of you

From the statements, Grove works out what kind of saver you are: whether your money mostly goes to essentials, how steady your income is, and how well you're saving.

The advice depends on that profile. Someone with uneven pay is told to build a cash buffer first. Someone spending more than they earn is told to close that gap before thinking about a retirement date.

<img src="docs/images/profile-peanut.jpg" alt="Peanut describing the month as essential-heavy" width="700" />

### 4. Compares you with other Canadians

Grove also shows how you compare with other people: your spending in each category against the average for your province, your saving rate against your age group, your income against the provincial median, and your rent against your city.

<img src="docs/images/peer-comparison.jpg" alt="Chart of the sample account's spending share by category against the Ontario average, and its saving rate against the age-group average" width="820" />

<img src="docs/images/income-comparison.jpg" alt="Overview card showing the stated salary against the Ontario median" width="560" />

<img src="docs/images/rent-comparison.jpg" alt="Housing detail comparing rent with the median one-bedroom in Toronto" width="560" />

The chart is drawn from Grove's own results for the sample account. The two cards are screens from the app.

### 5. Suggests where you could save

The Savings Booster finds suggestions in the month's own transactions, such as a merchant that charged you more often than usual, or two charges that look like duplicates. Most show how many months sooner you could retire if you followed them. You switch on the ones you'd actually do and see the new date before anything changes.

<img src="docs/images/savings-booster.jpg" alt="Savings Booster with suggestions and the date they would lead to" width="700" />

### 6. Works out when you could retire

The Plan page shows the date when your investments could cover your spending. Two sliders let you try a different plan: how much more you invest each month, and how much you'd spend in retirement. The date moves as you drag, and nothing is saved until you choose to keep it.

<img src="docs/images/plan.jpg" alt="Plan page with the retirement date and what-if sliders" width="900" />

## How it works

```mermaid
flowchart LR
    U[PDF statement] --> P[Statement parsers]
    P --> C[Categorizer]
    C --> DB[(Encrypted storage)]
    DB --> V[Reporting]
    V --> A[Engine]
    A --> R[(One stored result)]
    R --> FE[Pages]
```

Every bank lays out its statements differently, so each layout has its own parser. They all produce the same kind of transaction. Rules then sort each line into a category, and the transactions are stored encrypted.

Next, a reporting step summarizes spending and income by month. An engine then works out your typical month, how you compare with other Canadians, and your retirement date. Every page reads the same stored result, so two pages can't show different answers.

The same path, step by step: **[docs/architecture.md](docs/architecture.md)**

**Built with** React · Vite · Tailwind · Recharts · Python · FastAPI · Postgres (Supabase) · Playwright · Vitest · pytest · Docker

## How the AI is used

Grove never lets a language model do the maths. A model can be confidently wrong, and a wrong retirement date is worse than no date. So code works out every number, and the words only repeat those numbers.

**Peanut's notes are not written by a chatbot.** Each one is a sentence written in advance with blanks in it, and Grove fills the blanks with numbers it calculated. The same statements always give the same words.

<img src="docs/images/peanut-template.jpg" alt="A sentence with blanks, the values Grove calculated, and the resulting note from Peanut on the page" width="900" />

**A language model explains your profile in plain words.** This is the coach briefing, a prototype that isn't in the screens above. The model gets Grove's finished results and is only allowed to restate them. Every number it writes is checked against those results before anything is shown. Here it is for a made-up freelancer with uneven pay:

<img src="docs/images/profile-explained.jpg" alt="A freelancer's profile with the language model's explanation of each part, and the coach's first priority" width="900" />

## Privacy

- Transaction details are encrypted per user before they're stored.
- The uploaded PDF is thrown away once it has been read.
- In the app shown here, no transaction is sent to a language model. Peanut's notes are filled in from templates.

## How it was built

I had an AI coding agent, Claude Code, write most of Grove's code. An agent starts every session with no memory of the last one, and it writes code faster than I can read it. To make that work, I wrote three skills. A skill is a set of instructions the agent loads for one kind of task. I also set up a folder in the repo that acts as the project's memory.

```mermaid
flowchart LR
    M[("Project memory<br/>rules · plans · task files · worklog")] --> D["/development"]
    D --> T["/test"]
    T --> O["/documentation"]
    O --> M
    D -.logs as it goes.-> M
```

- **[`/development`](docs/skills/development.md)** picks up a task, checks what it depends on, loads the project's standards, builds it with tests and opens a pull request. Its first step is to start a worklog, so a session that dies halfway still leaves a record of the plan and how far it got.
- **[`/test`](docs/skills/test.md)** runs the test suites and the build, then checks the change for secrets, debug output and code without tests. It always reports in the same format, which makes one session's results easy to compare with the next.
- **[`/documentation`](docs/skills/documentation.md)** marks the task done, updates the tracker and lists what's now unblocked. It takes the list of changed files from the diff, because an agent left to itself will write down what it planned to do.

How the three fit together: **[docs/dev-workflow.md](docs/dev-workflow.md)**
