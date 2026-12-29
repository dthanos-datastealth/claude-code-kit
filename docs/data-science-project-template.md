# Data science project file: template

Copy everything below the line into `docs/data-science/PROJECT.md` in your project and fill it in. The
`claude-code-kit:data-scientist` agent reads that file at the start of every task. Keep it short, link to the detail,
and write "unknown" where you do not know: a wrong entry is worse than an empty one.

Do not put secrets, personal data or samples of confidential records in it.

---

# Data science project file

Last checked: YYYY-MM-DD, by whom

## Goal

- What the model decides, for whom, and what a wrong answer costs in each direction:
- How success is measured, on which data, and the mark it must reach:

## Data sets

Status is one of: draft; sealed, not checked; checked (the data check has read this version of the file and passed it).

| Name | Purpose (training, validation, testing, verification) | Where it is | Card | Status |
|---|---|---|---|---|
| | | | | |

## Held-out sets

Never used for training text, values, thresholds or tuning.

| Name | What it measures | Who may read its items |
|---|---|---|
| | | |

## Labels

- The classes and the written rule for each, with a link:
- What to do when the text does not settle it:

## What the product sends the model

Rows are read beside this before a set is sealed.

- A real request, or where to find one (no personal data here):
- The labels it asks for, how it cuts a long text, and what it expects back:

## The data check

`claude-code-kit:reading-and-sealing-synthetic-data` says what it must refuse. The project writes it.

- Command that checks and seals a set:
- Command that checks a file before a training launch, and what makes the training job refuse an unchecked file:
- Checks still to write:
- The owner, who alone may grant an exception, waive a refusal or set a reading aside:

| Date | Waiver or exception | File checksum and rows | Reason | Decided by |
|---|---|---|---|---|
| | | | | |

## Skill edits

- File that records each proposed skill edit as applied or declined, with the reason:

## Earlier results and decisions

| Date | Question or run | Result | Evidence | Decision |
|---|---|---|---|---|
| | | | | |

## Trusted sources

Papers, model cards and standards this project relies on, each with a link and the date it was read.

## Limits

- Spending allowed without asking, and who approves more:
- Where models and paid jobs may run:
- Licences allowed for models and data:
- Data that must never leave the project or be committed:

## Commands

- Build, train, score:
