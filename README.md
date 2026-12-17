# Grounding DINO Prompt Optimizer

A reusable Codex skill that converts ordinary Chinese or English object-detection requests into structured, ready-to-run Grounding DINO prompt specifications.

## What it produces

- Canonical lowercase English class prompts ending in periods
- One independent inference job per semantic class
- Three to eight synonyms or visual aliases per class
- Progressive fallback prompts using head nouns, visible attributes, and relations
- Per-class threshold calibration plans
- Class-wise NMS or Weighted Box Fusion configuration
- Explicit downstream logic for negation and other nonvisual conditions
- Stable JSON output for programmatic use

The skill never reports thresholds or accuracy as validated unless labeled validation results are actually supplied.

## Installation

Copy this repository into your Codex skills directory:

```bash
git clone https://github.com/xnimall/grounding-dino-prompt-optimizer.git ~/.codex/skills/grounding-dino-prompt-optimizer
```

Restart Codex or open a new task if the skill is not discovered immediately.

## Usage

Invoke the skill explicitly:

```text
$grounding-dino-prompt-optimizer

普通提示词：检测施工现场中未戴安全帽的工人、叉车和红色警告牌
用途：自动标注
优化目标：优先减少误检
```

The result includes a compact JSON specification containing independent prompt variants, fallback ladders, calibration grids, fusion settings, and required post-processing rules.

## Files

- `SKILL.md`: agent behavior and quality requirements
- `references/output-schema.md`: machine-readable output contract
- `agents/openai.yaml`: Codex UI metadata

## Important limitation

Prompt optimization primarily improves class matching, recall, and false-positive control. It does not guarantee tighter box coordinates. For higher localization IoU, combine prompt optimization with labeled validation, high-resolution inference, model fine-tuning, or mask-based boundary refinement.
