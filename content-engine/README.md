# content-engine

Turn a YouTube video into a full multi-platform content run — LinkedIn, Facebook, Instagram carousel, and TikTok — published directly via Blotato with no copy-paste required.

## Install

```bash
npx claude install content-engine
```

## What it does

Fetches a YouTube transcript automatically, generates platform-native content in your voice for each channel, and publishes immediately via the Blotato MCP. Includes a short-form clip brief for Reels/Shorts after editing. Update the Blotato account IDs in SKILL.md to point to your own connected accounts.

## Requirements

- `BLOTATO_API_KEY` — for multi-platform publishing
- Update account IDs in SKILL.md with your own Blotato-connected platform accounts
- Optional: `REDDIT_CLIENT_ID` / `REDDIT_CLIENT_SECRET` for auto Reddit posting
