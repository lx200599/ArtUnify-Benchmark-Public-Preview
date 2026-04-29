# ArtUnify Benchmark Public Preview

This repository is a public, sanitized preview of the private ArtUnify
Benchmark working project.

ArtUnify Benchmark is an experimental multimodal evaluation project for art
image generation, image editing, local restoration, and visual understanding.
The goal is to make model behavior easier to compare with reproducible task
protocols instead of relying on a few attractive demo images.

## What This Preview Shows

- A plain-language overview of the project goals.
- Representative task families used in the benchmark design.
- A small public sample of the `candidate200` task format.
- Internal dry-run summaries with public-safe status fields only.
- Method notes explaining Direct vs Stepwise protocols.

## What Is Not Included

This preview intentionally does not include:

- raw source images or generated model images
- API keys, account data, billing data, or private logs
- full model transcripts, base64 payloads, or remote execution artifacts
- unpublished full benchmark datasets
- public model rankings or leaderboard claims
- the full private development history

The private working project contains additional local artifacts, sidecar
outputs, and internal run records. Those are excluded from this public preview
to keep the release lightweight and review-safe.

## Current Status

The current public preview is for project review and capability demonstration.
It should not be treated as a finalized benchmark release.

The active design loop currently uses a 200-task candidate matrix with multiple
task families and two protocol modes:

- Direct: the model receives the task and produces the final answer or image.
- Stepwise: the model first produces a persisted intermediate artifact, then a
  second stage consumes that artifact to produce the final output.

## Intended Use Of API Credits

Additional model credits would be used for bounded, logged experiments:

- testing whether a model follows long art-related instructions
- comparing Direct and Stepwise behavior
- checking image-generation and image-editing task compliance
- evaluating strict-choice visual understanding questions
- recording failures honestly instead of repairing invalid outputs

## Publication Notice

No open-source license is attached yet. This public preview is provided for
review purposes only. Full benchmark artifacts, raw assets, and private
execution outputs are not included.

