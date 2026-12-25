---
name: model-training-runs
description: Use when planning, launching, watching or judging a model training or fine-tuning run (LoRA, full fine-tune, classifier, any job that updates weights), when choosing its learning rate, or when a run's loss looks flat, rises, or the library logs skipped or out-of-memory batches.
---

# Model training runs

## Core principle

A run can die silently: the gradient goes to zero, the loss goes flat, and the job keeps billing. A flat loss looks
the same as convergence. The run must stop itself on collapse, and someone must read its live figures, not its last
line.

## Before launch

| Check | How |
|---|---|
| The data is sealed | The set has a card and a reading on file (`reading-and-sealing-synthetic-data`). No value from a held-out set appears in it |
| The learning rate comes from this model's recipe | Read the model's own config or card and the library's default. Do not copy another model's rate |
| The library's failure behaviour is known | Read the code of the version the job installs. Does it raise, skip the batch, or zero the loss on an out-of-memory or non-finite step? |
| A guard is wired in | On each logged step it sees step, loss and gradient norm, and stops the run on the conditions below |
| The guard is tested | A recorded collapsed curve stops it at the expected step; a healthy noisy curve passes; the real trainer calls it on each logged step |
| The baseline is measured | The untrained or current model is scored on the same held-out data with the same code |
| The cost is stated | Price, limit and expected hours (`paid-generation-steps`) |

Karpathy's [recipe](https://karpathy.github.io/2019/04/25/recipe/) adds two cheap tests: become one with the data
before training, and overfit a single batch to show that the training code works.

## What the guard stops on

- a loss or gradient that is not finite
- a gradient norm of practically zero for several logged steps in a row
- a loss whose recent median stays far above its earlier lowest median (compare medians, not single points: healthy
  losses swing)
- more skipped batches than the plan allows after warm-up

Choose the limits by replaying the guard on one healthy and one collapsed curve. Write them in the plan.

## While it runs

Read the live log every few minutes: loss, gradient norm, learning rate, skipped batches. A zero gradient or a loss
climbing from its lowest point is a reason to stop now, not at the end.

## Judging the result

- **Collapsed overrides everything.** A zero or non-finite gradient, or a last tenth far above the lowest loss, means
  collapsed, whatever the tail looks like.
- **Compare the volume of output with the base model.** Count answers per input and the share of inputs with none. A
  model can have a healthy curve and answer nothing. An "outputs are identical" check passes on two empty outputs.
- **Score on held-out data only**, with the interval, and against the baseline.
- **Split the score** by values seen in training and values never seen, and by how the text arrives (typed, file,
  scan). A group nobody measured is "not tested", not "passed".
- **Compare at a fixed false-alarm rate.** Two models at different rates cannot be ranked on what they catch.
- **Do not tune on the held-out set.** Choosing a threshold or a checkpoint on it uses it up.
  Choose thresholds, checkpoints and data amounts on a separate validation set; score the held-out set once, at the
  end.

## Red flags (stop)

| Thought | Reality |
|---|---|
| "The loss is flat, it converged" | A zero gradient is flat too. Read the gradient norm |
| "Same family, same learning rate" | Each checkpoint has its own recipe |
| "An out-of-memory error would crash the job" | Some trainers skip the batch and go on |
| "I will look at the curve when it finishes" | That is hours of spend on a dead run |
| "I read the library's source" | The installed version, or another one? |
| "The average went up" | Which class went down? |
