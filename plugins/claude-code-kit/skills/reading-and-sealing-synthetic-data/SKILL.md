---
name: reading-and-sealing-synthetic-data
description: Use when deciding whether generated or relabelled data is good enough to scale up, seal, train on or score with, when choosing how many samples to read by hand, when setting up blind readers, when writing or checking a data set card, or when reviewing a change that produces data.
---

# Reading and sealing synthetic data

## Core principle

Nobody knows what is in a data set until someone reads it. Passing checks show that the checks passed. Read a sample
of the right size, record the reading, and seal only what has a reading on file.

## How many to read

To see at least one broken sample with a given chance, when a share `p` of the group is broken, read `n` samples
drawn at random, where `1 - (1 - p)^n` reaches that chance
([binomial distribution, NIST](https://www.itl.nist.gov/div898/handbook/eda/section3/eda366i.htm)):

| Share broken | 90% chance | 95% chance | 99% chance |
|---|---|---|---|
| 10% | 22 | 29 | 44 |
| 5% | 45 | 59 | 90 |
| 2% | 114 | 149 | 228 |

Report the share found with an interval, not alone. The Wilson interval holds up for small samples and shares near
zero ([NIST on proportion intervals](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm)).

The table applies to **each group** you want to speak about. Sixty samples over ten groups say little about any one.

## Rules

| Rule | What is checked | What stops |
|---|---|---|
| 1. Read before scaling | At least 60 pilot samples, read in full | The full write |
| 2. Read each risk group before sealing | At least 30 per group the plan named as risky (95% chance to meet a fault present in 10% of samples), more when the table asks for it | The seal |
| 3. A reading is a record | A file with the ids, the reader, the verdict and the reason per sample, and the draw's seed | The seal, without the file |
| 4. Readers answer before they see the label | The reader gives their own answer first; the stored label is compared afterwards | The reading, when the label was visible |
| 5. Two readers for judgement calls | Two readers work apart; disagreements are listed and settled against the written rule | The seal, with open disagreements |
| 6. Known answers in a blind label reading | Each packet carries items with settled answers on both sides. The pass mark, and the chance a careless reader reaches it, are computed first. Read the text behind any answer taken only from the plan | Any label correction from a packet below the mark; a new reader rereads it |
| 7. The text-shape check runs again at the seal | The whole set, not only new samples | The seal |
| 8. Held-out sets pass the same gates | Test data gets the same reading as training data | Any score reported from the set |
| 9. A review of a data change reads data | The reviewer reads at least 20 samples (working assumption), not only the code | The approval |

Do not re-judge a sample to change its verdict. A changed rule means a new reading of a new draw.

When the reader is a model, check it on samples with known answers first. Models can prefer their own text
([2404.13076](https://arxiv.org/abs/2404.13076)) and the position of an answer
([2406.07791](https://arxiv.org/abs/2406.07791)): use a different model from the writer and vary the order.

## What the card records

Follow [Datasheets for Datasets](https://arxiv.org/abs/1803.09010),
[Data Cards](https://arxiv.org/abs/2204.01075) or the
[Hugging Face card format](https://huggingface.co/docs/hub/datasets-cards). At least:

- name, purpose, and whether it is for training, testing or verification
- how it was made: source, writer model, prompt version, seed, code revision
- counts per class, as distinct (document, value) pairs, and the change from the previous version
- labels per answer for each class, and the reason for any one-sided class
- the reading: sample size, draw, verdicts, interval, link to the record
- known defects and what is not covered (a format nobody read is "not tested")
- licence, and a checksum per file

A sealed set is never edited in place. A repair makes a new version with its own card.

## Red flags (stop)

- "The automated checks pass." They test what someone thought of. Read.
- "We read some." How many, from which group, drawn how, recorded where?
- "It is only the test set." Published benchmarks contain
  [label errors](https://arxiv.org/abs/2103.14749) large enough to change which model looks best.
- "The reader agreed with the label." Did the reader see it first?
