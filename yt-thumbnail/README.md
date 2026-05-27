# yt-thumbnail

Generate 4K 16:9 YouTube thumbnails from a video transcript using Gemini image generation — produces 3 style options per video.

## Install

```bash
npx claude install yt-thumbnail
```

## What it does

Analyzes a transcript to extract the core theme, framework steps, and tools mentioned, then generates 3 thumbnail options in different visual styles (3D Digital Minimalism, Old vs New Contrast, Cinematic Dual-Hold). Each style is auto-scored against transcript signals, and each thumbnail is paired with a matching YouTube title option.

## Requirements

- `GOOGLE_API_KEY` — for Gemini image generation (`gemini-3.1-flash-image-preview`)
- Place your reference photo at `/Users/YOUR_USERNAME/Desktop/Duncan.png` (update path in scripts)
- Place brand logo assets at `/Users/YOUR_USERNAME/Desktop/The Build Room/_Brand Assets/Raster/Company Logos/` (update path)
