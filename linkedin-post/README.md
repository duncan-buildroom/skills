# linkedin-post

Write and publish a LinkedIn post in your voice — full pipeline from Reddit topic discovery to publishing via Blotato.

## Install

```bash
npx claude install linkedin-post
```

## What it does

Reads your ICP profiles, what-works data, and proof bank, then writes a LinkedIn post in your voice and publishes it directly via the Blotato MCP. Handles topic discovery (Reddit scraping), format selection, hook writing, and one-click publishing. Customize `voice.md` and `formats.md` with your own patterns.

## Requirements

- `BLOTATO_API_KEY` — for publishing via Blotato MCP
- Reddit scraping uses public endpoints (no API key needed)
- Customize `references/subreddits.json` with your niche subreddits
