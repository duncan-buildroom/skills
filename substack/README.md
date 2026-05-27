# substack

Generate and post a weekly newsletter issue to Substack — fully automated from topic selection to draft creation.

## Install

```bash
npx claude install substack
```

## What it does

Finds the biggest AI/tool drop of the week, picks the best angle for your audience, generates a long-form newsletter draft with a cover image, and creates the Substack draft ready for review. Designed around a weekly cadence but works on-demand with any topic.

## Requirements

- Substack Playwright automation (configured in SKILL.md) for draft creation
- vidIQ MCP for top-video context (optional — used to tie newsletter to recent YouTube content)
