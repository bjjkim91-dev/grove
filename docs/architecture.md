# How Grove works

This page shows how a bank statement becomes a retirement date, step by step. For a tour of the product, see the [README](../README.md).

```mermaid
flowchart TB
    PDF[PDF statement] --> PARSE["Statement parser<br/>one per bank layout"]
    PARSE --> CAT["Categorizer<br/>rules, then your own corrections"]
    CAT --> REC[("Transactions<br/>stored encrypted")]
    REC --> VIEWS["Reporting<br/>spending and income by month"]
    VIEWS --> AN["Engine<br/>typical month · peer comparison · retirement plan"]
    AN --> ROW[("One stored result")]
    ROW --> PAGES["Overview · Your months · Plan"]
    PAGES -->|"an edit or a new upload"| AN
```

## Reading the statement

Every bank lays out its statements differently. Grove has a parser for each layout, covering chequing and credit-card statements from TD, RBC, CIBC, BMO, Scotiabank and National Bank. They all produce the same kind of transaction.

Rules then sort each line into a category. If no rule matches, the line is flagged for you to check. When you correct a category, Grove remembers it for next time. No language model is involved.

## Storing it

Transaction details are encrypted per user before they're stored, and the PDF is thrown away once it has been read.

## Working out the answer

A reporting step summarizes spending, income and what's left each month. The engine reads those summaries, along with what you've told Grove about yourself. It works out what a typical month looks like, how you compare with Statistics Canada averages, where you could cut back, and your retirement date.

## Showing it

Every page reads the same stored result, so the date on the Overview and the date on the Plan page are always the same. Peanut, the coach, sums the result up in a sentence using templates, so it can only quote a number that was actually calculated.

Grove shows a date once it has enough complete months of statements and a starting balance to work from.

When you try a what-if, you see a preview and nothing is saved. Anything that changes the answer, like a new upload or a corrected category, makes the engine run again.
