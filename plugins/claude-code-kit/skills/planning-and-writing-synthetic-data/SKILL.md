---
name: planning-and-writing-synthetic-data
description: Use when planning or launching model-written synthetic training or test data (a planner picks topics, values and counts; a writer model turns each plan into text), when choosing how often a value repeats, writing the writer prompt or its acceptance check, running a pilot before the full write, or when a pilot rejects many drafts for one reason.
---

# Planning and writing synthetic data

## Core principle

A count can be met by text no person would believe. Every gate a synthetic set passes must look at the text itself,
not only at counts of what is in it. The plan, the writer prompt and the writer's check are where that starts.

## The failure these rules prevent

A planner asks for one value many times. The prompt says "use it exactly this many times". The only check compares
the count. The writer meets the count by stacking the value on bare lines, the check passes every draft, and the
fault is found after the full set is paid for.

## Rules

| Rule | What is checked | What stops |
|---|---|---|
| 1. Cap repeats by default | The planner caps copies per value. Exceeding the cap needs a named option. The plan step prints the spread of planned copies | The plan step, when a value exceeds the cap |
| 2. The prompt states the layout | The prompt says where a repeated value goes in a real text of this kind, and what is never done (a value alone on its line, a repeated line, a field that exists only to hold a copy). Where the text must show an answer, the prompt names a situation that shows it, never the answer itself, and says what the person does, not what the text must avoid | Prompt review, before the pilot |
| 3. Check the text shape on every write | Every draft, not only repairs, passes the text-shape test of the data check (`reading-and-sealing-synthetic-data`), by the same function | The draft |
| 4. Counts and layout travel together | Each plan row carries its copy count and the layout it expects (form field, sentence, table cell) | The plan step, on a count without a layout |
| 5. Floors count distinct things | Quantity floors count distinct (document, value) pairs per class. The share of mentions that are repeats is printed | The seal |
| 6. Name the risk groups | The plan lists the groups most likely to break (high counts, long texts, forms, answers taken only from the plan) so that reading can sample each | The plan review |
| 7. The pilot proves what it sampled | The pilot draws from the population the full run targets, prints the ids and asserts that each is in the target list | The pilot |
| 8. One dominant rejection reason stops the run | If one reason passes the share the plan sets (half, when it sets none), read about 20 accepted and 20 rejected drafts for that reason before any retry or prompt change | The run |
| 9. Preview, read, then scale | Write a small preview, read it, change the plan or prompt, then scale. `reading-and-sealing-synthetic-data` says how many to read | The full write, when there is no reading on file |
| 10. Closed lists match the generator | Where a label comes from a closed list of values, compare the list with every value the generator can draw | The plan step, on any value outside the list |
| 11. Report the variety of wording | For each class, print how many different lead-ins and layouts surround its values | The plan review, when a class has only a few |
| 12. Balance the answers, not only the classes | For each class, print the labels per answer (for example keep and release). A class with almost all labels on one side needs a written reason | The plan review |
| 13. Hold the rows against what the product asks | No row asks for a label the product never asks for, and the labels a row asks for do not tell its answer. The project's check tests both. Rows that leave out a label the product asks for are counted and reported | The seal |

The defaults in rules 8 and 12 are working limits, not published ones. Set your own in the plan and say why.

**Rule 13 has two sides.** If rows with one answer ask for fewer labels than rows with the other, the model can
learn the list of labels instead of the text, and the product never sends that list. Making every row ask for every label
is not a safe repair by itself: the labels asked for are part of the model's input, so the change can also do harm.
Train both ways and compare on the validation set before choosing, and report the conflict with the figures.

## Published support

- NVIDIA's [NeMo Data Designer](https://docs.nvidia.com/nemo/datadesigner/) documents a preview-and-iterate step
  before generating at scale.
- [FineWeb](https://arxiv.org/html/2406.17557) filters documents by duplicated lines, among other signs, and picks
  thresholds by comparing good and bad data.
- A [survey of model-written data](https://arxiv.org/html/2406.15126) reports that generated sets often contain
  noisy samples and need curation.
- Anthropic's [prompting guide](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/be-clear-and-direct)
  asks for specific instructions. A count is a constraint; the layout is the format.

## Red flags (stop)

- "The check passes, so the text is fine." The check may be enforcing the fault.
- "Most rejections have one reason; more retries will get through." Read them first (rule 8).
- "Acceptance is high, so the pilot passed." Acceptance says nothing about the text. Read it.
- "The cap exists, it is just off by default." Then every new set keeps the fault (rule 1).
- "The floor is met." Check what the floor counts (rule 5).
- "Asking for other labels changes no data." It changes the model's input (rule 13).
- "The training slot is booked." A deadline does not move a gate. Report the risk with the pilot's figures.
