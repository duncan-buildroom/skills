# lead-magnet

Generate a full lead magnet (prompt pack, playbook, guide, or swipe file) from any topic and push it directly to Notion — with 3 LinkedIn promo posts included.

## Install

```bash
npx claude install lead-magnet
```

## What it does

Researches the topic, writes a complete lead magnet as Notion-ready JSON, pushes it to your Notion database via `scripts/push_to_notion.py`, then drafts 3 LinkedIn post variations with different hooks to promote it. Can optionally derive the topic from a YouTube transcript.

## Requirements

- `NOTION_API_KEY` — for pushing to your Notion database
- Update `[YOUR_NOTION_DATABASE_ID]` in SKILL.md with your actual Notion database ID
