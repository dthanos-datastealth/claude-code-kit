---
name: synthetic-data-defects
description: Use when a defect is found in training, test or verification data (junk text, wrong or missing labels, repeated values, leaked test values), when planning a repair of a data set, when a rebuilt set has fewer labels than before, or when deciding whether sibling sets share a fault.
---

# Defects in synthetic data

## Core principle

A defect found in one sample belongs to the process that made it. Find every set that process touched, repair the
samples instead of dropping them, and fix the default so that the next set is clean.

## Rules

| Rule | What is checked | What stops |
|---|---|---|
| 1. Scan every sibling set, by kind of fault | Name the kind of fault, not only the case seen. The check that finds it runs over every set from the same planner, writer or labeller, held-out sets and earlier versions included. Counts are listed per set. A search's hits are a floor: a reader answers a random sample of what it did not flag | Closing the defect, and the next build or training |
| 2. Record it on the card | The defect goes on the card of each affected set, as an open item, on the day it is found. The project's check refuses a card with an open item (`reading-and-sealing-synthetic-data`) | Sealing, training on or scoring with the set |
| 3. Repair, do not drop | Broken samples are rewritten or relabelled. Removing any needs a written decision by the owner of the data | The rebuild, when samples are missing |
| 4. Nothing is dropped against the parent version | The project's check compares sample ids, texts, answers and counts per class with the parent file. A fall passes only by an exception (rule 11 of `reading-and-sealing-synthetic-data`) | The build and the seal |
| 5. Fix the default | The generator is changed so that a run with no options produces clean data | Closing the defect |
| 6. One check, one place | The rule that defines the defect lives in one function used by the writer, the seal and the scan | The review, on a second copy |

## When the counts fell

Count twice before saying that data was lost:

1. Mentions: every occurrence.
2. Distinct (document, value) pairs: each value once per document.

A fall in mentions with no fall in pairs is the removal of repeated copies. A fall in pairs is a loss, and rule 4
applies. Removing duplicates tends to leave a trained model as good or better
([Lee et al., 2107.06499](https://arxiv.org/abs/2107.06499)), but only a trained model proves it for your data.

## Order of work

1. Show the defect in the data: ids and the text, not a description.
2. Find the cause in the process, with evidence, before changing anything.
3. Scan the siblings (rule 1) and record the result (rule 2).
4. Fix the process, then repair a small batch and read it.
5. Repair the rest, compare (rule 4), read again, and seal a new version.

Early faults in data grow downstream and are found late
([Data Cascades](https://research.google/pubs/everyone-wants-to-do-the-model-work-not-the-data-work-data-cascades-in-high-stakes-ai/)).
The scan is cheap; a second training run is not.

## Red flags (stop)

- "Only a few samples are affected." In this set. What about the others?
- "The search found them all." Its hits are a floor (rule 1).
- "It is noted in the tracker." A note stops nothing. Put it on the card (rule 2).
- "Filter them out." Which classes lose labels, and how many?
- "The counts fell, so data was lost." Count distinct pairs first.
- "The model will average it out." Name the evidence, or repair.
- "The repair run is clean." Would a new set made with the default options be clean?
