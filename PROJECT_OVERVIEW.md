# Project Overview

## Plain-Language Summary

ArtUnify Benchmark is a project for testing how well AI models handle art and
image tasks.

Many image models can produce impressive examples, but a few good examples do
not answer the practical questions developers care about:

- Did the model actually follow the instruction?
- Did it preserve the requested style or visual feature?
- Did it change only the part it was asked to change?
- Can it explain or judge an image in a structured way?
- Does it behave consistently across many tasks, not just one cherry-picked
  prompt?

ArtUnify tries to answer those questions by using structured tasks, fixed
checking rules, and recorded run status.

## Task Families

The current task design covers four families.

### 1. Constrained Art Generation

The model receives a text prompt and must create an original artwork under
clear visual constraints, such as style, brushwork, composition, or color.

### 2. Controlled Transfer

The model receives a source image and a transformation instruction. It should
preserve the important identity of the source image while changing the target
visual factor.

### 3. Crop Restore

The model receives a cropped or incomplete image region and must restore it in
a way that remains visually coherent with the original artwork.

### 4. Visual Factor Diagnosis

The model observes an artwork or generated result and answers structured
questions about factors such as style, composition, brushwork, or visual
consistency.

## Why Direct And Stepwise Both Matter

Direct tasks show whether a model can complete a request in one pass.

Stepwise tasks show whether a model can follow a more controlled workflow:

1. Stage 1 produces an intermediate artifact, such as a refined prompt or
   structured plan.
2. Stage 2 must consume that Stage 1 artifact and produce the final result.

This makes it easier to see whether failures come from task understanding,
image generation, image editing, or final answering.

## Current Candidate200 Loop

The private working project currently maintains a 200-task candidate matrix.
The public preview includes only a small sample and summary reports.

The current design loop is internal dry-run work. It is used to check task
quality, output contracts, adapter boundaries, and model behavior before any
formal benchmark release.

## How Agent Tools Are Used

ArtUnify itself is not an agent product. Agent tools such as Codex or OpenClaw
are used as development assistants for reading runbooks, checking scripts,
building summaries, and keeping the experiment workflow organized.

The benchmark's core object is still multimodal evaluation: tasks, protocols,
outputs, checks, and evidence records.

