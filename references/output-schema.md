# Output schema

Return JSON using this shape. Omit optional fields only when they do not apply; keep the remaining keys stable for downstream parsing.

```json
{
  "source_request": "用户原始提示词",
  "language": "zh-CN",
  "optimizer_version": "1.0",
  "classes": [
    {
      "class_id": "snake_case_stable_id",
      "display_name_zh": "中文显示名",
      "canonical_prompt": "canonical english noun phrase.",
      "independent_prompts": [
        "canonical english noun phrase.",
        "visual synonym.",
        "alternate common name."
      ],
      "fallback_ladder": [
        {"level": 1, "prompt": "head noun.", "condition": "default"},
        {"level": 2, "prompt_template": "{visible_attribute} head noun.", "condition": "use when the attribute is known from the task or image metadata"},
        {"level": 3, "prompt_template": "{visible_attribute} head noun {visible_relation_or_location}.", "condition": "use to disambiguate multiple instances"}
      ],
      "calibration": {
        "status": "required",
        "box_threshold_start": 0.30,
        "text_threshold_start": 0.25,
        "selection_metric": "precision@iou0.50",
        "search_grid": {
          "box_threshold": [0.15, 0.20, 0.25, 0.30, 0.35, 0.40, 0.45, 0.50, 0.55],
          "text_threshold": [0.15, 0.20, 0.25, 0.30, 0.35, 0.40]
        }
      },
      "fusion": {"scope": "within_class_only", "method": "nms", "iou_start": 0.50, "alternative": "wbf"}
    }
  ],
  "inference_plan": [
    {"class_id": "snake_case_stable_id", "run_prompts_separately": true, "prompt_source": "classes[].independent_prompts", "map_results_to": "snake_case_stable_id"}
  ],
  "postprocessing_rules": [],
  "validation_required": true
}
```

## Rules for populated values

- `canonical_prompt` is also the first element of `independent_prompts`.
- Each string in `independent_prompts` is run in a separate model call. It must not contain multiple dot-separated classes.
- Use placeholders in fallback templates when the user did not provide a concrete visible attribute or relation.
- Change `calibration.status` to `validated` only when labeled validation results are available. Then add `validation_samples`, `metric`, `metric_value`, `selected_box_threshold`, `selected_text_threshold`, and the evaluated dataset/split.
- `box_threshold_start`, `text_threshold_start`, and `iou_start` are provisional defaults, not performance claims.
- Put business rules such as “person without helmet” in `postprocessing_rules`, expressed as positive entity detections plus spatial reasoning.

## Negation decomposition example

For “detect workers without safety helmets”, create independent positive classes for `person.` and `safety helmet.`. Add a postprocessing rule: associate helmet boxes with person head regions; mark a person as `without_safety_helmet` only when no helmet is associated. Do not use `person without a helmet.` as the only detection prompt.
