# Method Overview

## Evaluation Philosophy

ArtUnify Benchmark focuses on repeatable task design rather than isolated demo
images. Each task should make clear:

- what the model receives
- what the model should produce
- which constraints matter
- which behaviors are forbidden
- how the result will be checked

The project records failed or incomplete outputs instead of silently repairing
them. This makes model limitations visible.

## Protocols

### Direct Protocol

In the Direct protocol, the model receives the task input and produces the
final output in one pass.

This is closest to normal user-facing use.

### Stepwise Protocol

In the Stepwise protocol, the task is split into two stages:

1. Stage 1 produces a persisted intermediate artifact.
2. Stage 2 consumes that artifact and produces the final output.

This checks whether the model can follow a controlled multi-step process.

## QA Checklist

Each task can include checklist items such as:

- Does the output answer the task goal?
- Does it preserve the required artistic attribute?
- Does it avoid copying or drifting from the source?
- Is the result coherent enough to judge?
- Does it avoid adding unrelated dominant content?

The checklist is designed to make review more explicit and less dependent on
subjective impressions.

## Current Internal Dry-Run Status

The private project currently uses dry-run summaries to track which cells were
ready, executed, failed, skipped, or blocked by runtime/adapter limitations.

Those summaries are useful for engineering and experiment planning, but they
are not a public leaderboard.

