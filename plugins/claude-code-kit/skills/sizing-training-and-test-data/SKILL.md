---
name: sizing-training-and-test-data
description: Use when asking how much data is enough, whether a smaller or cleaned set is still enough to train on, how many samples a test needs, what pass mark or stop rule to use, or when a threshold or sample size has no stated basis.
---

# Sizing training and test data

## Core principle

A test's size can be computed. A training set's size cannot be: published work gives ranges and warnings, and only a
trained model scored on held-out data settles it. Say which of the two you are doing, and give the basis for every
number.

## Test data: compute it

Choose the claim first: "at least `r` of cases are right, with 95% confidence". Then compute the number of cases and
the failures allowed from the binomial distribution. For `r` = 95% at 95% confidence:

| Failures allowed | Cases needed |
|---|---|
| 0 | 59 |
| 1 | 93 |
| 2 | 124 |
| 3 | 153 |

For `r` = 99% with no failures: 299 cases. These counts use a one-sided 95% bound; the two-sided interval for 0 failures
in 299 reaches 1.23%, so say which one you report.

Then compute the **chance of passing**. A model that is exactly at the mark nearly always fails such a test. Work out
the chance that a model as good as you expect passes; if it is low, the test needs more cases, not a better day.

Also:

- Report an interval with each share: Clopper-Pearson for a guarantee, Wilson for a description
  ([NIST](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm)).
- The cases must be independent. Ten values in one document are not ten cases if they fail together.
- The claim covers one group. A mark per class needs the cases per class.
- Many classes at once: some will fail by chance. Give the chance of passing bad data, and of failing good data, for one
  class and for all classes together. Decide before the test how that is handled.
- Set size, mark and stop rule before looking. Looking early and stopping on a good result breaks the confidence.

## Training data: what published work says

| Finding | Source |
|---|---|
| A fine-tuned BERT model needed about 25 examples (news) to almost 50 (biomedical) to learn a class at all; results levelled off at about 100 or more | [2105.00828](https://arxiv.org/abs/2105.00828) |
| In low-resource languages, named-entity results levelled off after about 1,000 generated data points for most languages | [2505.16814](https://arxiv.org/abs/2505.16814) |
| Going from 300 to 3,000 generated samples gained little; more varied values gained more | [2403.11103](https://arxiv.org/abs/2403.11103) |
| In a de-identification task, synthetic data at the original size did as well as four times as much | [2502.14677](https://arxiv.org/abs/2502.14677) |
| Models memorise names shared by training and test data and generalise less than the score suggests | [2004.12126](https://arxiv.org/abs/2004.12126), [2101.00160](https://arxiv.org/abs/2101.00160) |
| Removing near-duplicates leaves language models as good or better | [2107.06499](https://arxiv.org/abs/2107.06499) |
| Repeating a small share of the data many times harms a model far more than its size suggests | [2205.10487](https://arxiv.org/abs/2205.10487) |

These come from other models and tasks. They support a starting point, not a minimum for yours. No source gives an
exact minimum; say so when asked.

## Rules

1. Count distinct (document, value) pairs, not mentions.
2. Variety beats volume: different values, wordings and layouts per class before more copies.
3. A class that nearly disappears is the real danger. List the smallest classes, not the total.
4. Size each class on real values. Count near misses (values that look like the class and are not) apart.
5. No value from a held-out set in training data. Check by comparing values, not by trusting the split.
6. To learn whether more data helps, train on part and on all of it and compare on a validation set at a fixed
   false-alarm rate, by class, for seen and unseen values. Keep the held-out set for the one final score.
7. Write the basis beside each number: a computation, a source, or "working assumption".

## Red flags (stop)

- "Forty should be enough." For which claim, at what confidence?
- "More is always better." More copies are not more data.
- "The total is about the same." Which class fell?
- "It passed 20 out of 20." With 20 cases and no failures, the 95% lower bound is about 86%.
