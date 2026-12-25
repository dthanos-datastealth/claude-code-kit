---
name: paid-generation-steps
description: Use when a data generation, labelling, judging or rewriting job calls a paid model API or rents compute, when estimating its cost, when choosing or changing the model or provider for it, or when asking for approval to spend.
---

# Paid generation steps

## Core principle

Everything that can be checked for free is checked before the first paid call, and every paid step can stop itself.

## Rules

| Rule | What is checked | What stops |
|---|---|---|
| 1. Free checks first | A dry run builds every request, validates every plan and output path, and prints the number of calls and tokens and the price range | The first paid call |
| 2. Pin the model and the provider | The exact model id, provider, precision and decoding settings are written in the run's record. Fallback to another provider is off unless the plan allows it | The run, on an unpinned setting |
| 3. A spending stop per step | Each step has a limit in currency, enforced in the code that makes the calls, with the spend so far printed | The step, at its limit |
| 4. Steps can be approved one at a time | Pilot, full write, labelling and judging are priced and approved apart | The next step, without approval |
| 5. Compare before changing a model | A new model or provider runs on the same small sample as the old one, and the outputs are read | The change |
| 6. Read the pilot before paying for the rest | A reading on file (`reading-and-sealing-synthetic-data`) | The full run |
| 7. Runs can resume | Finished outputs are written as they arrive and skipped on restart | The launch, when a restart would pay twice |

With a router, one model id can be served by several providers with different precision, limits and prices. Look at the
[list of endpoints](https://openrouter.ai/docs/api/api-reference/endpoints/list-all-endpoints-for-a-model) and set the
[provider options](https://openrouter.ai/docs/guides/routing/provider-selection) explicitly.

## Asking for approval

State, in plain words:

- what the money buys and which decision or result it leads to
- the expected cost, the range, and the limit at which it stops
- how the estimate was made (measured tokens per call from the pilot, times calls, times today's price)
- what was already done for free, and what happens if the answer is no

Prices change. Fetch them on the day, and price again if the plan changes.

## Red flags (stop)

- "It is cheap, just run it." A wrong prompt at scale costs the rerun as well.
- "Same model, another provider." Compare the outputs (rule 5).
- "The estimate says it fits." Is the limit in the code?
- "It failed halfway, start again." Resume; do not pay twice (rule 7).
