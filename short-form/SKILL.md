---
name: short-form
description: "Repurpose a long-form YouTube video into short-form clips for Reels, Shorts, and TikTok. Identifies clip-worthy moments from the transcript, generates hooks, captions, and hashtags per clip. Trigger on phrases like 'create shorts from this video', 'repurpose for short-form', 'make reels from my video', 'turn this into shorts', 'clip this video', or any request to extract short-form content from a YouTube video."
---

# Short-Form Repurposing Engine

Turn a long-form YouTube video into 3-5 short-form clips optimized for Reels, Shorts, and TikTok. Identifies the most clip-worthy moments, generates platform-specific hooks and captions, and provides timestamps for editing.

## When This Skill Activates

**Activate when the user wants to:**
- Create Reels, Shorts, or TikTok clips from a YouTube video
- Repurpose long-form content into short-form
- Identify the best clips from a video
- Generate captions and hooks for short-form content

**Example triggers:**
- "Create shorts from my latest video"
- "Repurpose this for short-form"
- "What are the best clips from this video?"
- `/short-form` or `/short-form <youtube-url>`

## Pipeline

### Step 1 — Get the Transcript

**If the user provided a YouTube URL**, use it.

**If the user said "latest video"**, auto-detect:
```bash
yt-dlp --flat-playlist --playlist-end 1 --print url --print title "https://www.youtube.com/@YOUR_YOUTUBE_CHANNEL/videos"
```

Confirm: "Found your latest video: [TITLE]. Pulling clips from this one."

Fetch transcript in order:

**Method 1 — yt-dlp original captions:**
```bash
yt-dlp --write-sub --sub-lang en-orig --skip-download --sub-format json3 -o "/tmp/yt-transcript" "<youtube-url>"
```

Fall back to auto-generated:
```bash
yt-dlp --write-auto-sub --sub-lang en --skip-download --sub-format json3 -o "/tmp/yt-transcript" "<youtube-url>"
```

Parse json3:
```bash
node -e "
const fs = require('fs');
const dir = '/tmp';
const file = fs.readdirSync(dir).find(f => f.startsWith('yt-transcript') && f.endsWith('.json3'));
if (!file) { console.error('No subtitle file found'); process.exit(1); }
const data = JSON.parse(fs.readFileSync(require('path').join(dir, file), 'utf8'));
const text = data.events.filter(e => e.segs).map(e => e.segs.map(s => s.utf8 || '').join('')).join(' ').replace(/\n/g, ' ').replace(/\s+/g, ' ').trim();
console.log(text);
"
```

**Validation:** Sanity-check first 1-2 sentences against video title. Wrong transcript → try next method.

If all methods fail: "Captions aren't available yet — YouTube takes 30-60 minutes after upload."

### Step 1b — Load Short-Form Intelligence

Read these before identifying clips (in parallel with transcript parsing):

- `~/Documents/Obsidian Vault/05-Content/what-works.md` — Instagram section; extract which hook patterns, formats, and clip types have over-performed and what's flopped
- `~/Documents/Obsidian Vault/05-Content/instagram-intelligence/cross-creator-synthesis.md` — Sections "What All Three Agree On" and "Top Frameworks to Teach"; use as a scoring lens for which moments are most clip-worthy

**How to apply when scoring clips:**
- Prioritize moments that match consensus short-form patterns: contrarian reframe, "most people" contrast, permission removal
- Downweight moments that match known flops: Day X series framing, instructional hooks, "how-to" without result
- When writing captions, check ICP language from what-works so the caption matches how the audience actually thinks

---

### Step 2 — Identify Clip-Worthy Moments

Scan for **3-5 best short-form moments** (30-90 seconds each, ~75-225 words).

**Clip-worthy:**
1. Self-contained insight — makes sense without the full video
2. High shock value — surprising stat, counterintuitive claim (70+ shock score)
3. Emotional peak — passion, frustration, excitement in delivery
4. Quotable statement — a line worth screenshotting
5. Demo moment — visual reveal that works vertical
6. Contrarian take — bold opinion that sparks debate

**NOT clip-worthy:**
- Setup without payoff
- References to other parts of the video
- Wide-screen-only walkthroughs
- Transitions between topics

### Step 3 — Generate Content Per Clip

For each clip:

**Clip Title:** Working title for reference.

**Approximate Timestamps:** Start → End (~150 words/minute estimate if needed).

**Transcript Excerpt:** Exact words from this segment.

**Hook (first 1-3 seconds):**
- Text overlay: 2-5 words, first frame
- Spoken opening: First sentence — immediate curiosity or tension
- Horseman desire: Money / Time / Health / Status

**Rewritten Script:** Tightened version if needed, or "Use as-is" if already tight.

**Caption (paste straight into Blotato):**
- One-line hook
- 1-2 lines value tease
- CTA: "Follow for more → @YOUR_YOUTUBE_CHANNEL"

**Hashtags:** 5-8 tags — mix of broad (#ai #claudecode) and niche (#buildroom #aiautomation).

**Platform Notes:**
- **Reels:** Text overlays throughout, trending audio optional
- **Shorts:** Should make sense on loop — rewatchability = algorithm
- **TikTok:** Raw/authentic > polished, conversation-starter hooks

### Step 4 — Rank Clips

1. Best for reach (broadest appeal, highest shock)
2. Best for conversions (drives YouTube or Build Room)
3. Best for engagement (sparks comments)

### Step 5 — Output

```
## Video: [Title]
**Source:** [YouTube URL]
**Clips identified:** [N]

---

### Clip 1: [Title] — Best for [reach/conversions/engagement]

**Timestamps:** [MM:SS — MM:SS]
**Duration:** ~[X] seconds

**Hook:**
- Text overlay: "[2-5 words]"
- Spoken: "[First sentence]"

**Transcript excerpt:**
> [Exact words]

**Rewritten script:** [Tightened / Use as-is]

**Caption:**
[Ready-to-paste for Blotato]

**Hashtags:** #tag1 #tag2 #tag3
```

### Step 6 — Save

Save to `~/content/YYYY-MM-DD-<slug>/short-form.md`.

## Key Principles

- **First frame decides everything.** Short-form lives or dies in 1 second.
- **Self-contained > teaser.** Deliver value in the clip. Give value, THEN mention the full video.
- **Vertical thinking.** Only pick moments that genuinely work in the format.
- **3-5 clips per video is the sweet spot.**
- **Duncan's voice is direct and conversational.** Captions shouldn't sound copywritten.
