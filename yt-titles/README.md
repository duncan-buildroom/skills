# yt-titles

Generate 10 YouTube title options for a video by analyzing what's already working on your channel and applying those patterns to new content.

## Install

```bash
npx claude install yt-titles
```

## What it does

Pulls your channel's top-performing videos via `scripts/channel_performance.py`, identifies the hook patterns and title structures that drove views, then applies those patterns to your new topic. Outputs 10 title options scored by pattern match and click potential.

## Requirements

- `GOOGLE_API_KEY` — for YouTube Data API to pull channel performance data
- Update the channel ID in `scripts/channel_performance.py` with your own YouTube channel ID
