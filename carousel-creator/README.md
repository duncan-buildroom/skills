# carousel-creator

Create branded Instagram carousel posts from any topic, YouTube transcript, or GitHub trending data — with AI-generated slides rendered as images.

## Install

```bash
npx claude install carousel-creator
```

## What it does

Takes a topic, YouTube URL, transcript, or GitHub repo as input and produces a full carousel: writes slide copy using proven frameworks, generates images via AI image generation, burns text overlays for video carousels, and outputs final slide files ready to upload. Handles both photo-overlay and solid-background styles. Customize `references/brand-style.md` with your own colors and fonts.

## Requirements

- Image generation API (configured in SKILL.md — currently set up for Nano Banana Pro)
- `ffmpeg` installed for video carousel overlays
- Update `references/brand-style.md` with your brand colors and typography
