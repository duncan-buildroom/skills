# angle-mine

Find YouTube video angles you haven't covered yet — scans competitor content, compares against your archive, and surfaces ranked gaps.

## Install

```bash
npx claude install angle-mine
```

## What it does

Scans recent competitor content (configurable lookback via `--days=N`), loads your published video archive, then finds the gaps — topics they're making that you haven't touched. Outputs 5-8 ranked angles with a brief rationale for each. Feeds directly into `/outlines` for the next step.

## Requirements

No API keys required. Configure competitor channels and your video archive path in SKILL.md.
