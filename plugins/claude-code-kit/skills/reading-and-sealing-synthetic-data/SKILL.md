---
name: reading-and-sealing-synthetic-data
description: Use when deciding whether generated or relabelled data is good enough to scale up, seal, train on or score with, when choosing how many samples to read by hand, when setting up blind readers, when writing the check a data file must pass, when writing or checking a data set card, when an exception or a waiver is proposed, or when reviewing a change that produces data.
---

# Reading and sealing synthetic data

## Core principle

Nobody knows what is in a data set until someone reads it, and no set is called checked until code that reads the file
has passed it. Read a sample of the right size, record the reading, run the check, and seal only what passes both.

## The check that blocks

The kit does not ship this check: the project writes it, because only the project knows its labels and its product.
The project file names the command. If there is none, say so, call no set checked, and propose writing it.

One command reads the rows of the file, exits non-zero, and names every problem. It refuses:

| Subject | Refused |
|---|---|
| The file | No rows, or a form the check cannot read |
| Labels | A label the product never asks for; requested labels that give the answer away; a class taught with one answer only, unless an exception gives the reason |
| Held-out values | A value from a held-out set, in a training file |
| Text shape | A text with one value alone on two or more of its lines, or made mostly of one value. A line that stands three times is counted for the reader, not refused, since sound forms repeat lines |
| The parent version | A missing row, a changed text or answer, a class with fewer values. The card holds the parent's checksum; a copy of the file itself is no parent. A first version records "no parent", confirmed by the owner |
| The readings | No reading, one made on another version of the file, a group read short (rule 2), a broken sample |
| The card | A required field missing, or an open item |

- **At the seal**, the check writes its figures into the card. Nobody types them in.
- **At the launch**, it runs again on the bytes that are sent. The training job refuses a file no check has passed.
- **On an older set**, it runs and records the result without changing the set. Until then, say "sealed, not checked".
- **On itself**: plant each fault in a copy of a sound file and see it refused. A check nobody saw fail proves nothing.

## How many to read

To see at least one broken sample with a given chance, when a share `p` of the group is broken, read `n` samples
drawn at random, where `1 - (1 - p)^n` reaches that chance
([binomial distribution, NIST](https://www.itl.nist.gov/div898/handbook/eda/section3/eda366i.htm)):

| Share broken | 90% chance | 95% chance | 99% chance |
|---|---|---|---|
| 10% | 22 | 29 | 44 |
| 5% | 45 | 59 | 90 |
| 2% | 114 | 149 | 228 |

Report the share found with a Wilson interval, not alone (`sizing-training-and-test-data`).

The table applies to **each group** you want to speak about. Sixty samples over ten groups say little about any one.

## Rules

| Rule | What is checked | What stops |
|---|---|---|
| 1. Read before scaling | At least 60 pilot samples, read in full | The full write |
| 2. Read each risk group before sealing | At least 30 per group the plan named as risky (95% chance to meet a fault present in 10% of samples), more when the table asks for it, beside the random sample. Read every row of a group with fewer than 30. An answer taken only from the plan is a risk group: read the text behind it. No check can know a group you did not name | The seal |
| 3. A reading is a record | A file that starts with the checksum of the file read, the draw's seed, the population, the share not to be missed, the sample size, the groups and the reader; then the id, verdict and reason per sample, written as each is read | The seal, without a reading of this version |
| 4. Readers answer before they see the label | The reader gives their own answer first; the stored label is compared afterwards | The reading, when the label was visible |
| 5. Two readers for judgement calls | Two readers work apart; disagreements are listed and settled against the written rule | The seal, with open disagreements |
| 6. Known answers in a blind label reading | Each packet carries items with settled answers on both sides. The pass mark, and the chance a careless reader reaches it, are computed first | Any label correction from a packet below the mark; a new reader rereads it |
| 7. The readers' brief is held against the plan | Before the draw, one packet is read whole and each line of the brief is set beside the plan's rule and the owner's decision, exceptions included. A line you derived is marked so, and the owner confirms it | The draw |
| 8. Rows are read beside a real request of the product | At least 30 drawn rows, or every row of a smaller file (the basis of rule 2). Rows drawn for rule 2 may serve, once their blind answer is recorded. Each is read as the model receives it and beside a request the product sent for the same kind of text. Per row: what the product asks and the row does not, how the product cuts the text, what it expects back, whether the text alone gives the answer | The seal |
| 9. Held-out sets pass the same gates | Test data gets the same check and reading as training data. An answer key changes only where a reading of the text supports the other answer, and every changed answer is read. Scores are given apart for samples with and without a known fault. Before a wrong score is blamed on training, a blind reader reads values scored wrong and right | Any score reported from the set |
| 10. A review of a data change reads data | The reviewer reads at least 20 samples (working assumption), not only the code | The approval |
| 11. An exception names its rows and its approver | The owner approves each one (rule 12). It gives what it allows, the reason, exactly the rows it excuses, the checksum of the one file version it holds for, who approved it and when. It goes on the card. One without an approver, one that matches nothing, or one that names other rows than it excuses, is refused | The seal and the launch |
| 12. Setting a check or a reading aside is the owner's decision | Granting an exception, waiving a refusal, setting a reading's result aside, or training on a set whose reading found broken samples is asked of the owner, with the figures; the record holds who, when and why. Neither the agent nor its coordinator decides | The seal and the launch |

Do not re-judge a sample to change its verdict. A changed rule means a new reading of a new draw.

**What rule 8 finds.** A row can be sound, with a true label, and still teach the wrong thing, for
example through the labels it asks for (rule 13 of `planning-and-writing-synthetic-data`). If there is no product yet,
use the request as specified and say so on the card.

When the reader is a model, check it on samples with known answers first. Models can prefer their own text
([2404.13076](https://arxiv.org/abs/2404.13076)) and the position of an answer
([2406.07791](https://arxiv.org/abs/2406.07791)): use a different model from the writer and vary the order. A judge
model's score is not a reading.

## What the card records

Follow [Datasheets for Datasets](https://arxiv.org/abs/1803.09010),
[Data Cards](https://arxiv.org/abs/2204.01075) or the
[Hugging Face card format](https://huggingface.co/docs/hub/datasets-cards). At least:

- name, purpose, and whether it is for training, testing or verification
- how it was made: source, writer model, prompt version, seed, code revision
- the parent version and its checksum, or "first version, no parent" with the owner's confirmation
- counts per class, as distinct (document, value) pairs, and the change from the previous version
- labels per answer for each class, and the reason for any one-sided class
- the check: its version, its figures, each exception and waiver
- the readings: sample size, draw, groups, verdicts, interval, link to the record
- known defects, open items, and what is not covered (a format nobody read is "not tested")
- licence, and a checksum per file

A sealed set is never edited in place. A repair makes a new version with its own card.

## Red flags (stop)

- "The automated checks pass." They test what someone thought of. Read.
- "The card verifies, so the set is checked." Fields and checksums say nothing about the rows. Run the check.
- "The coordinator accepted it." Rule 12: the owner, with the figures.
- "It is only the test set." Published benchmarks contain
  [label errors](https://arxiv.org/abs/2103.14749) large enough to change which model looks best.
- "The reader agreed with the label." Did the reader see it first?
