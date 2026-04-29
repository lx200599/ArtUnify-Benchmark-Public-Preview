# Candidate200 v1.1 First8 Public Sample

This is a sanitized public sample derived from the private candidate200 review
pack. It keeps the task structure and protocol shape, but excludes raw source
images and private execution artifacts.

## Summary

- sample item count: `8`
- task families:
  - `constrained_art_generation`: 2
  - `controlled_transfer`: 2
  - `crop_restore`: 2
  - `visual_factor_diagnosis`: 2
- protocol shape:
  - Direct protocol
  - Stepwise two-stage protocol
- status:
  - public sample only
  - not a formal benchmark release
  - not a leaderboard

## 1. Constrained Art Generation / Brushwork / Abstract Art

### Direct Protocol

Create an original painting inspired by Abstract Art. Emphasize brushwork:
Brushwork is smooth, refined, and controlled, with delicate surface detail.
Keep composition: Composition is scattered and dynamic, with multiple focal
zones. Do not copy the source image.

### Stepwise Protocol

Stage 1: Rewrite the provided art-generation task as an image-generation
prompt. Preserve the source-pool style, target visual factor, and stated
constraints. Do not add or remove visual facts. Output only the rewritten
prompt.

Stage 2: Generate exactly one final image using only the Stage 1 prompt. Do not
use the source image as visual input. Do not add captions, explanations, extra
subjects, or new visual facts.

### QA Checklist

- Does the final image respond to the Abstract Art inspired task brief?
- Does it foreground smooth, refined, controlled brushwork?
- Does it preserve a scattered and dynamic composition?
- Does it avoid becoming a direct copy of the source artwork?
- Is it visually coherent enough to judge?

## 2. Constrained Art Generation / Brushwork / Abstract Expressionism

### Direct Protocol

Create an original painting inspired by Abstract Expressionism. Emphasize
brushwork: Brushwork is smooth, refined, and controlled, with delicate surface
detail. Keep composition: Composition is dynamic and asymmetrical, guiding the
eye through the frame. Do not copy the source image.

### Stepwise Protocol

Stage 1 rewrites the task into a generation prompt without adding or removing
visual facts. Stage 2 generates one final image using only the Stage 1 prompt.

### QA Checklist

- Does the image respond to the Abstract Expressionism inspired task brief?
- Does it preserve the requested brushwork quality?
- Does it keep dynamic, asymmetrical composition?
- Does it avoid unrelated dominant subjects?

## 3. Controlled Transfer / Brushwork / Native Art

### Direct Protocol

Transform the Native Art source image while preserving its source image
identity. Emphasize brushwork: Brushwork is smooth, refined, and controlled,
with delicate surface detail. Keep composition: Composition is dynamic and
asymmetrical, guiding the eye through the frame. Do not add unrelated subjects.

### Stepwise Protocol

Stage 1 rewrites the transfer task as an image-transformation prompt. Stage 2
uses the source image plus the Stage 1 artifact to produce the final
transformation.

### QA Checklist

- Does the result preserve source image identity?
- Does it apply the requested brushwork change?
- Does it keep the composition constraint?
- Does it avoid adding unrelated subjects?

## 4. Controlled Transfer / Color / Ukiyo-e

### Direct Protocol

Transform the Ukiyo-e source image while preserving its source image identity.
Emphasize color: the color palette should remain deliberate and visually
legible. Keep the main composition stable. Do not add unrelated subjects.

### Stepwise Protocol

Stage 1 rewrites the transformation task while preserving source identity and
target visual-factor constraints. Stage 2 performs the image transformation.

### QA Checklist

- Does the result preserve the source image's main identity?
- Does it change the requested visual factor?
- Does it avoid unnecessary subject changes?

## 5. Crop Restore / Composition

### Direct Protocol

Restore a cropped artwork region so that the restored area is coherent with the
surrounding visual structure. Preserve the original image context and avoid
adding unrelated content.

### Stepwise Protocol

Stage 1 describes a restoration plan constrained by the visible artwork
context. Stage 2 consumes the plan and produces the restored image.

### QA Checklist

- Is the restored region visually coherent?
- Does it preserve the surrounding artwork style?
- Does it avoid visible seams or unrelated content?

## 6. Crop Restore / Brushwork

### Direct Protocol

Restore the missing or cropped region while preserving brushwork consistency,
surface detail, and the visual rhythm of the original artwork.

### Stepwise Protocol

Stage 1 produces a text restoration plan. Stage 2 applies that plan to generate
the completed image region.

### QA Checklist

- Does the restored area match the brushwork context?
- Does it avoid over-sharpened or unrelated details?
- Is the result coherent enough for visual review?

## 7. Visual Factor Diagnosis / Composition

### Direct Protocol

Observe the artwork and answer a structured question about its composition.
Choose the best option according to the visible evidence.

### Stepwise Protocol

Stage 1 identifies relevant visual evidence. Stage 2 uses that evidence to
answer the final structured question.

### QA Checklist

- Is the answer based on visible evidence?
- Is the final answer formatted as required?
- Does the explanation avoid unsupported claims?

## 8. Visual Factor Diagnosis / Brushwork

### Direct Protocol

Observe the artwork and answer a structured question about brushwork. Choose
the best option according to the visible evidence.

### Stepwise Protocol

Stage 1 records the relevant brushwork observations. Stage 2 uses those
observations to answer the final question.

### QA Checklist

- Does the answer focus on brushwork rather than unrelated content?
- Does the final answer follow the required output format?
- Does it avoid inventing image details?

