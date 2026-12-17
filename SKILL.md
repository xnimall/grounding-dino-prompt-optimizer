---
name: grounding-dino-prompt-optimizer
description: Convert ordinary Chinese or English object-detection requests into executable Grounding DINO prompt sets, with canonical English class names, independent per-class inference, visual aliases, fallback referring expressions, threshold-calibration plans, and ensemble/NMS or WBF configuration. Use when preparing or improving text prompts for Grounding DINO detection or pseudo-labeling; do not claim measured accuracy without labeled validation data.
---

# Grounding DINO Prompt Optimizer

Turn the user's ordinary detection request into a reproducible prompt specification. Preserve the intended objects and distinctions; do not expand the detection scope without saying so.

## Workflow

1. Parse the request into canonical target classes, attributes, relations, exclusions, and scene/domain context.
2. Normalize every target to a concise, lowercase English noun phrase ending in `.`. Use everyday visually grounded terminology likely to occur in image captions. Do not use instructions such as “detect”, “find”, “accurately”, or “draw a tight box”.
3. Create one independent inference job per canonical class. Never combine different classes into one Grounding DINO prompt. If the user explicitly requests a combined prompt as well, provide it only as an optional compatibility field with classes separated by ` . `.
4. Give each class 3–8 prompts total: one canonical name plus distinct synonyms or visual aliases. Prefer real naming variants; do not pad the list with near-duplicates. Run aliases separately and map their detections back to the canonical class.
5. Create a fallback ladder for ambiguous instances:
   - level 1: head noun;
   - level 2: head noun plus a visible attribute;
   - level 3: head noun plus visible attribute and relation/location.
   Use only details supplied by the user or clearly marked optional placeholders. Never invent image-specific colors, positions, counts, brands, or relations.
6. Separate negation and nonvisual business logic from grounding. Grounding DINO should detect positive visual entities; conditions such as “without a helmet”, “not damaged”, ownership, or compliance require detections plus downstream spatial/rule logic.
7. Specify per-class score calibration and result fusion. With labeled validation data, select prompts and thresholds using measured metrics. Without it, label values as starting points and `calibration_status: required`; never present them as optimized measurements.
8. Return the output contract below, followed by no more than three concise implementation notes when they materially help.

## Calibration and fusion

- Start a search grid at `box_threshold: 0.15..0.55 step 0.05`, `text_threshold: 0.15..0.40 step 0.05`, and `nms_iou: 0.40..0.70 step 0.05`; adapt it when the user provides known operating values.
- Optimize the metric that matches the goal: precision-first pseudo-labeling uses precision at a specified IoU; recall-first review uses recall; tight boxes emphasize AP75 or mean IoU.
- Select prompt and threshold settings on a labeled validation split and report the split, metric, sample count, and winning values.
- Fuse aliases only within the same canonical class. Default to class-wise NMS. Suggest WBF when several aliases repeatedly localize the same instance and calibrated scores are comparable.
- Do not merge boxes across different canonical classes unless the user supplies an explicit class mapping.

## Output contract

Read [references/output-schema.md](references/output-schema.md) and follow it. Always include the compact ready-to-run JSON. Place assumptions and unresolved ambiguity outside the JSON.

## Quality checks

Before responding, verify:

- Every prompt is English, lowercase, concise, and ends with `.`.
- Each inference job contains exactly one semantic class.
- Each class has 3–8 useful prompt variants total.
- Synonyms map to a stable canonical class ID.
- Fallback descriptions contain only visible information and become progressively more specific.
- Negation is implemented as downstream logic, not relied upon as a text prompt.
- Unvalidated thresholds are explicitly provisional.
- No empirical precision, recall, AP, or IoU is fabricated.
