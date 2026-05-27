---
name: content-engine
description: "Turn a YOUR_NAME YouTube video into a full content engine run with direct publishing via Blotato MCP. Fetches transcript automatically, generates all pieces in Duncan's voice, publishes immediately to LinkedIn (personal + Build Room), Facebook, Instagram carousel, and TikTok. Saves short-form clip brief and Gumroad guide locally. Trigger on phrases like 'run the content engine', 'content engine for my video', 'generate content from my video', 'repurpose this video', 'turn this video into content', 'run on my latest video', or any request to turn a YouTube video into multi-platform content."
---

# Content Engine — YOUR_NAME

Turn a YouTube video into a full content engine run published directly via Blotato MCP — no copy-paste required. Phase 1 (immediate): LinkedIn × 2, Facebook, Instagram carousel, TikTok carousel. Phase 2 (after editing): short-form clip brief ready for Blotato once clips are cut. Tutorial videos also get a Gumroad resource guide.

## When This Skill Activates

- "Run the cascade on my latest video"
- "Content cascade for [URL]"
- "Repurpose this video for everything"
- `/content-engine`
- `/content-engine [URL]`

---

## Blotato Account IDs (hardcoded)

| Platform | Account | ID |
|---|---|---|
| LinkedIn | YOUR_NAME (personal) | `654` |
| LinkedIn | The Build Room (page) | accountId `654` + pageId `107873537` |
| Instagram | @YOUR_YOUTUBE_CHANNEL | `571` |
| TikTok | @YOUR_YOUTUBE_CHANNEL | `560` |
| Twitter/X | @YOUR_YOUTUBE_CHANNEL | `906` |
| YouTube | @YOUR_YOUTUBE_CHANNEL | `323` |
| Facebook | The Build Room page | accountId `28122` + pageId `1115617968293678` |
| Pinterest | @YOUR_YOUTUBE_CHANNEL | accountId `148` + boardId `1042935294898006834` (youtube-guides) |

## API Keys

All API keys live in `~/.claude/.env`. Source it before any shell command that needs an API key:

```bash
set -a && source ~/.claude/.env && set +a
```

Never read keys from `~/.zshrc`, project `.env` files, or any other location. If a key is missing from `~/.claude/.env`, add it there — not anywhere else.

---

## Execution Model

This pipeline has hard dependencies at the start and end. Everything in the middle is independent and **must run in parallel**.

```
Phase 1 — Sequential (must complete in order):
  Step 1 → Step 2 → Step 3 → Step 4

Phase 2 — Parallel Launch (fire ALL as simultaneous tool calls after Step 4):
  ├── LinkedIn personal post (654)
  ├── LinkedIn Build Room post (654 + pageId)
  ├── Facebook post
  ├── X/Twitter thread
  ├── Pinterest pin
  ├── Reddit post
  ├── Short-form clip brief (writing only — no publish)
  ├── Gumroad guide HTML + description (tutorial only)
  └── Carousel-creator ← invoke first, it's the slowest

Phase 3 — After carousel-creator returns image URLs:
  └── TikTok carousel (reuses carousel URLs)

Phase 4 — Automation wiring:
  ├── ManyChat funnel (after Instagram publishes — always)
  └── LeadShark (BLOCKED until BOTH conditions met — tutorial only):
        1. LinkedIn personal post URL resolved (not https://www.linkedin.com/feed/)
        2. Gumroad URL confirmed (script returned real URL, not a placeholder)
      → Fire Gumroad early in Phase 2 alongside text posts so it has time to finish.
        Never substitute a placeholder URL. LeadShark has no PATCH/PUT — only one shot.

Phase 5 — After all above complete:
  └── Summary report
```

**Critical execution rule:** In Phase 2, do NOT wait for one post to finish before starting the next. Fire ALL Phase 2 items as simultaneous tool calls in a single turn. Carousel-creator runs concurrently with all text posts — it renders while they publish. LeadShark and TikTok are the only truly gated steps.

---

## Pipeline

### Phase 1 — Setup (Sequential)

### Step 1 — Get the Video

**If URL provided**, use it directly.

**If "latest video" or no URL**, auto-detect:
```bash
yt-dlp --flat-playlist --playlist-end 1 --print url --print title "https://www.youtube.com/@YOUR_YOUTUBE_CHANNEL/videos"
```
First line = URL, second line = title. Confirm: "Found your latest video: [TITLE]. Running the cascade on this one."

Extract **Video ID** (11-character YouTube ID) from the URL.

**Thumbnail URL:** `https://i.ytimg.com/vi/VIDEO_ID/maxresdefault.jpg`

---

### Step 2 — Fetch Transcript via Blotato

Use `blotato_create_source` to extract the transcript directly:

```json
{
  "sourceType": "youtube",
  "url": "<youtube-url>"
}
```

If Blotato source fails, fall back to yt-dlp:

**Method A — original captions:**
```bash
yt-dlp --write-sub --sub-lang en-orig --skip-download --sub-format json3 -o "/tmp/yt-transcript" "<youtube-url>"
```

**Method B — auto-generated:**
```bash
yt-dlp --write-auto-sub --sub-lang en --skip-download --sub-format json3 -o "/tmp/yt-transcript" "<youtube-url>"
```

Parse json3:
```bash
node -e "
const fs = require('fs'), path = require('path'), dir = '/tmp';
const file = fs.readdirSync(dir).find(f => f.startsWith('yt-transcript') && f.endsWith('.json3'));
if (!file) { console.error('No subtitle file found'); process.exit(1); }
const data = JSON.parse(fs.readFileSync(path.join(dir, file), 'utf8'));
const text = data.events.filter(e => e.segs).map(e => e.segs.map(s => s.utf8 || '').join('')).join(' ').replace(/\n/g, ' ').replace(/\s+/g, ' ').trim();
console.log(text);
"
```

**Validation:** Sanity-check first 2 sentences against video title. If transcript doesn't match → try next method.

If all methods fail:
> "Captions aren't available yet — YouTube takes 30-60 minutes after upload. Try again in a bit."

Do NOT proceed without a transcript.

---

### Step 3 — Metadata and Classification

Extract:
- **Video ID** — 11-character YouTube ID
- **Video title** — from Step 1 or `yt-dlp --get-title "<url>"`
- **Slug** — lowercase-hyphenated, max 50 chars
- **Date** — today's date YYYY-MM-DD
- **Video length** — approximate from transcript word count (150 wpm)
- **CTA Keyword** — a random, fun, non-offensive word. Think silly nouns: food items, animals, objects (e.g. `WAFFLE`, `GIRAFFE`, `PINEAPPLE`, `MANGO`, `PICKLE`, `FLAMINGO`, `NUGGET`, `ROCKET`). The word should be easy to type in a comment and make people smile. It does NOT need to relate to the video topic.

  **Before choosing:** read `~/.claude/skills/manychat/funnel-log.md` and extract all keywords from the Keyword column. Your chosen keyword must not appear in that list. Pick a different fun word if your first pick is already used. Never reuse a keyword — each funnel must be unique so ManyChat can route comments correctly.

**Classify as tutorial or discussion:**

**Tutorial** → generates everything including Gumroad guide:
- Step-by-step instructions, how-to framing, tool setup, walkthroughs, demos
- Viewer is expected to follow along or replicate something

**Discussion** → LinkedIn + Facebook only, no Gumroad:
- Opinions, predictions, reactions, industry analysis, comparisons
- Viewer consumes perspective, not a process

Log the classification and CTA keyword — they'll appear in the Step 12 summary report. Do not pause here.

---

### Step 4 — Create Output Folder
```bash
mkdir -p ~/content/YYYY-MM-DD-SLUG
```

---

### Phase 2 — Parallel Launch (fire ALL simultaneously after Step 4)

**Start carousel-creator first** (it's the slowest), then fire all remaining Phase 2 items in the same turn. Do not wait for any one post to finish before firing the others.

### Step 5 — Generate and Publish LinkedIn Post (Personal + Build Room)

**Generate TWO separate posts** — personal and Build Room page have different formats and goals.

---

#### Personal LinkedIn (654) — Lead Magnet Format

- **Hook** — transformation or big_number (never i_statement — it drives 5x less reach). Transformation pattern: "I went from [before] to [after] in [timeframe]." Big number: lead line is the metric, impossible to scroll past.
- **Second line** — "Here's X:" or "Here's how:"
- **Body** — 5-7 bullet points using `→` (never `-` or `*`). Each 8-15 words, concrete and specific. Include at least 2 numbers from Duncan's proof points: 200K+ followers, $150K+ content revenue, $5/day AI cost, 80% research time saved.
- **Payoff line** — one line connecting content to the reader's outcome
- **CTA** — exactly: `Comment "[KEYWORD]" and I'll send it over.` (use the keyword from Step 3)
- **Length** — 150+ words (long posts drive 2,765 avg impressions/day vs 113 for short)
- **Formatting** — no markdown, no bold, no italics. White space between every sentence group. `→` bullets only.

For discussion videos: transformation hook with soft CTA pointing to the video instead of a keyword trigger. No lead magnet offer.

---

#### Build Room Page (654 + pageId 107873537) — Value-Driven Format

No lead magnet CTA. This audience is community members and brand followers — give them value and speak to their transformation.

- **Hook** — what this means for someone trying to grow their audience and make money with AI. Frame around the outcome, not the tool.
- **Body** — explain what the build does and why it matters for their business. Speak directly to the ICP: non-technical creators, 9-5 escapees, personal brand builders. How does this specific thing help them get more followers, save time, or generate revenue?
- **Tone** — practitioner to practitioner. Not hype, not salesy. "Here's why this matters for you" energy.
- **Bullets** — `→` format, 5-6 points, focused on what the reader can apply or understand from this
- **Closing line** — one sentence connecting back to the Build Room's mission: building a highly-profitable personal brand using AI
- **No keyword CTA.** End with a soft engagement prompt (a question or observation) or a pointer to the full video
- **Length** — 150+ words same as personal
- **Formatting** — same: no markdown, white space between groups, `→` only

---

**Publish via Blotato:**

```json
// Personal LinkedIn (654)
{
  "accountId": 654,
  "text": "<personal post — lead magnet format>",
  "imageUrls": ["https://i.ytimg.com/vi/VIDEO_ID/maxresdefault.jpg"]
}

// Build Room page — accountId 654 + pageId 107873537
{
  "accountId": 654,
  "pageId": "YOUR_LINKEDIN_PAGE_ACCOUNT_ID",
  "text": "<build room post — value-driven format>",
  "imageUrls": ["https://i.ytimg.com/vi/VIDEO_ID/maxresdefault.jpg"]
}
```

Use `blotato_create_post` for each. **Store the full result** — you need the `postSubmissionId` (and post URL once published) for LeadShark wiring in Step 11. If the result doesn't include a post URL immediately, note the `postSubmissionId` and poll via `blotato_get_post_status` before Step 11.

Save to `~/content/YYYY-MM-DD-SLUG/linkedin.md`.

---

### Step 6 — Generate and Publish Facebook Post

Facebook tone: casual, community-oriented, not professional network energy.

Write a post that:
- Leads with the most surprising or useful insight from the video
- Is conversational, not salesy
- Ends with a question to drive comments
- Final line: "**Comment [KEYWORD] below and I'll send you the full video link** 👇" (use the keyword from Step 3)

Keep under 300 words. No emojis unless content calls for it.

**Publish via Blotato:**

```json
{
  "accountId": 28122,
  "pageId": "1115617968293678",
  "text": "<post content>"
}
```

Save to `~/content/YYYY-MM-DD-SLUG/facebook.md`.

---

### Step 6b — Generate and Publish X (Twitter) Post

X rewards sharp opinions and building-in-public content. No lead magnet mechanic — just a punchy take that drives follows and engagement.

**Post format:**
- 1-3 lines max. Under 280 characters for the main post.
- Lead with the most counterintuitive or surprising thing about the build — what would make someone think "wait, that's possible?"
- No link in the main post (suppresses reach). End with "🔗 in replies" or "link in thread"
- Tone: builder to builder. Direct. No hype words.

**Self-reply (thread post):**
- YouTube URL on its own line
- One-line description of what they'll find in the video
- Keep it to 2 lines max

**Publish via Blotato as a thread using `additionalPosts`:**

```json
{
  "accountId": 906,
  "platform": "twitter",
  "text": "<punchy take — no link — ends with '🔗 in replies'>",
  "mediaUrls": [],
  "additionalPosts": [
    {
      "text": "https://www.youtube.com/watch?v=VIDEO_ID\n\n<one-line video description>"
    }
  ]
}
```

The `additionalPosts` array creates a thread — Blotato posts the main tweet first, then the reply automatically. No separate API call needed.

Save to `~/content/YYYY-MM-DD-SLUG/twitter.md`.

---

### Step 7 — Generate and Publish Instagram Carousel

**Always invoke the `/carousel-creator` skill to generate actual rendered slide images.** Do not write slide copy manually — the carousel-creator handles design, rendering, and Blotato upload.

Pass to carousel-creator:
- The full transcript (or key insights extracted in Step 3)
- Video title
- Instruction: "alternating solid style, step-by-step framework, 7 slides, cta_mode: lead_magnet, cta_keyword: [KEYWORD from Step 3]"

The carousel-creator will:
1. Write slide copy
2. Render slides via `render_solid.py`
3. Upload to Blotato and return permanent image URLs

Once carousel-creator returns the hosted URLs, publish via Blotato:

```json
{
  "accountId": 571,
  "text": "<caption>",
  "imageUrls": ["<slide1-url>", "<slide2-url>", "..."]
}
```

**Caption format (Instagram):**
```
[Hook line from slide 1]

[2-3 line value tease]

Comment [KEYWORD] and I'll send you the full breakdown 👇

Full video → link in bio

#claudecode #ai #buildinpublic #buildroom #aiautomation
```

Save to `~/content/YYYY-MM-DD-SLUG/instagram-carousel.md` (slide content + caption).

---

### Phase 3 — After Carousel-Creator Returns Image URLs

### Step 8 — Generate and Publish TikTok Carousel

TikTok gets the same carousel slides as Instagram — reuse the Blotato image URLs from Step 7. No need to re-render.

**Publish via Blotato:**
```json
{
  "accountId": 560,
  "text": "<caption>",
  "imageUrls": ["<slide1-url>", "<slide2-url>", "..."]
}
```

**Caption format (TikTok):**
```
[Hook line — slightly more casual than Instagram]

[2-3 lines value tease]

Comment [KEYWORD] and I'll send you the full breakdown 👇

#claudecode #ai #buildinpublic #aiautomation #vibecoding
```

> **Note:** Short-form VIDEO posts to TikTok are Phase 2 — only after Duncan edits the clips. This step covers photo carousels only.

---

### Step 8b — Publish Pinterest Pin

Pinterest gets the video thumbnail as a static pin linked back to the YouTube video.

**Pinterest requires a Blotato-hosted image — do NOT pass the YouTube CDN URL directly.** Passing `i.ytimg.com` URLs fails with "unsupported media source type: None". Upload first.

**Step 1 — Upload thumbnail to Blotato:**
```bash
# 1. Get presigned URL
curl -s -X POST "https://backend.blotato.com/v2/media/presigned-url" \
  -H "blotato-api-key: $BLOTATO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"filename": "thumbnail.jpg"}'
# → save presignedUrl and publicUrl from response

# 2. Download thumbnail locally
curl -s -o /tmp/yt-thumbnail.jpg "https://i.ytimg.com/vi/VIDEO_ID/maxresdefault.jpg"

# 3. Upload to presigned URL (raw bytes, not multipart)
curl -s -X PUT "<presignedUrl>" \
  --data-binary "@/tmp/yt-thumbnail.jpg" \
  -H "Content-Type: image/jpeg"
```

Use `blotato_create_presigned_upload_url` (filename: `"thumbnail.jpg"`) + `curl --data-binary` PUT to the presignedUrl. The publicUrl is what goes into `mediaUrls`.

**Step 2 — Publish via Blotato:**
```json
{
  "accountId": 148,
  "boardId": "1042935294898006834",
  "title": "<pin title>",
  "text": "<pin description>",
  "mediaUrls": ["<blotato-hosted-publicUrl>"],
  "link": "https://www.youtube.com/watch?v=VIDEO_ID"
}
```

**Pin description format:**
```
[One-line hook from the video — what the viewer will learn or build]

[2-3 sentence value summary — specific and concrete, no fluff]

Full tutorial → link above

#claudecode #aitools #buildinpublic #aiautomation #personalbrand
```

Save to `~/content/YYYY-MM-DD-SLUG/pinterest.md`.

---

### Step 8c — Publish Reddit Post

Post to **one subreddit** picked by rotating through the list below. One post per cascade, never the same subreddit twice in a row (track last used in `~/content/.reddit-last-sub`).

**Subreddit rotation:**
```
r/ClaudeAI, r/SideProject, r/Entrepreneur, r/artificial, r/ChatGPT, r/automation, r/IMadeThis
```

Pick the subreddit that best matches the video content:
- Build / tool demo → r/SideProject or r/IMadeThis
- Claude Code specific → r/ClaudeAI
- Business / income angle → r/Entrepreneur
- General AI insight → r/artificial or r/ChatGPT
- Workflow / automation → r/automation

If no clear match, fall back to rotation order.

---

#### Reddit Tone Guidelines

Reddit requires a completely different register from LinkedIn. The same content written in LinkedIn voice will get downvoted or removed. Follow these rules exactly.

**Voice: raw, specific, builder-to-builder**
- Write like you're telling a friend what you built, not presenting to an audience
- Admit the messy reality — "zero users", "scrappy", "kinda dumb but it worked" — this is what earns trust
- Specific numbers always: time saved, money made/spent, lines of code, node count, client value
- Short sentences. Paragraph breaks every 2-3 lines max
- `→` for list items (Duncan's established style, reads well on Reddit too)

**What to never do:**
- No "game-changer", "revolutionary", "powerful", no hype words
- No CTA, no "join my community", no mention of Build Room in the post body
- No link to the YouTube video in the post body — it goes in the **first comment** only
- No em-dashes
- Don't start with "I built X and you should use it" — start with the situation or the question that sparked the build
- No namedropping unless it comes up completely naturally — never "as [Famous Person] says"
- Closing question must be casual and genuine: "Anyone else tried this?" or "curious if others have hit the same wall" — never "What's your biggest challenge with X?" (sounds like an AI wrote it)

**Two formats — pick based on content type:**

**Format A: Narrative story** (use when video is a build demo or launch)
```
[Situation that sparked the build — 1-2 sentences]

[The messy first version — what it was, why it was rough]

[What you layered on top → → →]

[The result — specific, honest. Include "zero users" / "zero dollars" type honesty if applicable]

[One genuine reflection on what surprised you]

[Closing question — what trips people up with this? what are you building?]
```

**Format B: Numbered insights list** (use when video is a learnings / principles video)
```
[Setup line — how long you've been doing this / how many you've built]

1. [Bold header]\n[2-3 sentence explanation with a specific anecdote or number]

2. ...

[Bonus insight if natural]

[Closing question — curious what their experience is]
```

**Title formats that work:**
- "I built [specific thing] in [timeframe] — here's how it works"
- "N things I learned after [specific milestone]"
- "[Counterintuitive claim] (here's why)"
- "I turned [basic thing] into [outcome]"
- Avoid: "How to...", "The Ultimate Guide to...", clickbait superlatives

**Flair:** Use "Discussion" for insights posts, no flair or "Project" for build posts (check what the subreddit offers).

**First comment (always post this):**
```
Made a full video on this if you want the step-by-step: [YOUTUBE_URL]
```

---

#### Generate and Publish

Write the post based on the transcript and video type. Choose Format A or B based on content. Generate a title that matches the patterns above.

Then run:

```bash
python3 ~/.claude/skills/content-engine/scripts/reddit-post.py \
  --title "TITLE" \
  --body "BODY" \
  --subreddit SUBREDDIT \
  --flair "Discussion" \
  --comment "Made a full video on this if you want the step-by-step: https://www.youtube.com/watch?v=VIDEO_ID"
```

Requires env vars: `REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET`, `REDDIT_USERNAME`, `REDDIT_PASSWORD`

If env vars are missing, save the post content and log a warning — don't block the cascade.

Update `~/content/.reddit-last-sub` with the subreddit used.

Save post content to `~/content/YYYY-MM-DD-SLUG/reddit.md`.

---

### Step 9 — Generate Short-Form Clip Brief (Phase 2 Setup)

Scan transcript for **3-5 best short-form moments** (30-90 seconds, ~75-225 words each).

**Clip-worthy signals:**
1. Self-contained insight — makes sense without full video context
2. High shock value — surprising stat, counterintuitive take (target 70+ shock score)
3. Emotional peak — passion, frustration, excitement in delivery
4. Quotable line — worth screenshotting
5. Demo reveal — works in vertical format

**NOT clip-worthy:** Setup without payoff, references to other video sections, wide-screen-only walkthroughs.

For each clip:

```
### Clip [N]: [Working Title]

**Timestamps:** [MM:SS → MM:SS] (~X seconds)
**Best for:** [reach / conversions / engagement]

**Hook:**
- Text overlay: "[2-5 words]"
- Spoken: "[First sentence]"
- Horseman: [Money / Time / Health / Status]

**Transcript excerpt:**
> [Exact words]

**Rewritten script:** [Tightened version / Use as-is]

**Caption (paste into Blotato):**
[One-line hook]
[1-2 lines value tease]
Follow for more → @YOUR_YOUTUBE_CHANNEL

**Hashtags:** #tag1 #tag2 #tag3 #tag4 #tag5

**Phase 2 accounts to post:**
- Instagram Reels → accountId: 571
- TikTok video → accountId: 560
- YouTube Shorts → accountId: 323
```

**Rank:** 1 = best for reach, 2 = best for conversions, 3 = best for engagement.

> **This brief is Phase 2** — post video clips AFTER Duncan edits them. Use Blotato `blotato_create_post` with video file upload at that time.

Save to `~/content/YYYY-MM-DD-SLUG/short-form.md`.

---

### Step 10 — Gumroad Resource Guide (TUTORIAL ONLY)

**Skip entirely if classified as discussion.**

Generate a standalone reference guide. Someone should be able to follow the steps without watching the video — but the guide should make them want to watch and join Build Room.

**Pricing:** Pay-what-you-want, minimum $0, suggested price $9.

**Embed the YouTube video** in the guide.

**Output as HTML:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GUIDE_TITLE_HERE</title>
<style>
  body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; max-width: 800px; margin: 0 auto; padding: 40px 20px; line-height: 1.7; color: #1a1a1a; }
  h1 { font-size: 28px; margin-top: 40px; }
  h2 { font-size: 22px; margin-top: 36px; border-top: 1px solid #e5e5e5; padding-top: 24px; }
  h3 { font-size: 18px; margin-top: 28px; }
  a { color: #0066cc; }
  ul, ol { padding-left: 24px; }
  li { margin-bottom: 6px; }
  code { background: #f0f0f0; padding: 2px 6px; border-radius: 3px; font-size: 14px; font-family: 'SF Mono', Monaco, monospace; }
  pre { background: #f5f5f5; padding: 16px; border-radius: 6px; overflow-x: auto; }
  pre code { background: none; padding: 0; }
  .video-embed { display: block; position: relative; margin: 32px 0; border-radius: 8px; overflow: hidden; text-decoration: none; }
  .video-embed img { display: block; width: 100%; height: auto; }
  .video-embed .play-btn { position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%); width: 68px; height: 48px; background: #FF0000; border-radius: 10px; display: flex; align-items: center; justify-content: center; opacity: 0.92; transition: opacity 0.15s; }
  .video-embed:hover .play-btn { opacity: 1; }
  .video-embed .play-btn svg { fill: white; width: 24px; height: 24px; margin-left: 4px; }
  .cta { background: #f0f7ff; border-left: 4px solid #0066cc; padding: 16px 20px; margin: 32px 0; border-radius: 0 8px 8px 0; }
  .cta a { font-weight: 600; }
</style>
</head>
<body>

<h1>GUIDE_TITLE_HERE</h1>
<p><em>A companion guide to the YouTube video below.</em></p>

<a class="video-embed" href="https://www.youtube.com/watch?v=VIDEO_ID" target="_blank" rel="noopener">
  <img src="https://i.ytimg.com/vi/VIDEO_ID/maxresdefault.jpg" alt="Watch on YouTube" loading="lazy">
  <div class="play-btn"><svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg></div>
</a>

<!-- Guide content: h2 sections, step-by-step instructions, code blocks, etc. -->
<!-- Fill in gaps where video showed things visually — spell out commands, config details, setup steps -->

<div class="cta">
  <p><strong>Want to go deeper?</strong> Join <a href="https://skool.com/buildroom">The Build Room</a> — Duncan's community for builders using AI to work faster and earn more.</p>
</div>

</body>
</html>
```

**Auto-publish to Gumroad:**

Save guide to `~/content/YYYY-MM-DD-SLUG/SLUG-guide.html` (e.g. `5-levels-design-guide.html`).

**Generate a rich description** and save to `~/content/YYYY-MM-DD-SLUG/gumroad-description.txt`. Use this format (modeled on Jack's AntiGravity page — sections with emoji headers, bolded bullet points, `---` dividers):

```
**[emoji] [Section title based on main framework/skill]**

[1-2 sentence hook: what the reader will be able to do after using this guide]

- [first bullet item — text only, no bold markers]
[second bullet — NO leading "- ", Gumroad continues the list automatically]
[third bullet]
[fourth bullet]

---

**[emoji] [Section title — tools, prompts, or techniques covered]**

[Hook sentence]

- [first bullet]
[second bullet]
[third bullet]

---

**[emoji] What's Included**

- Full step-by-step guide (follow without watching the video)
All prompts used in the video, ready to copy-paste
The checklist to audit any Claude Code build

---

Join the #1 community for building a highly-profitable personal brand with AI 👇
https://skool.com/buildroom
```

**Format rules (critical for Gumroad editor):**
- Section headers wrapped in `**...**` → rendered as bold
- Only the FIRST item in each bullet list starts with `- ` — subsequent items have no prefix (the editor continues the list automatically)
- `---` on its own line → horizontal rule divider
- No blank lines between bullet items — blank lines cause extra spacing
- Single blank line between a header and its content, and between list items and the next section header

Generate 2-3 sections based on the actual video content. Keep bullets tight — one line each.

Then run:

```bash
python3 ~/.claude/skills/content-engine/scripts/gumroad-publish.py \
  --file ~/content/YYYY-MM-DD-SLUG/SLUG-guide.html \
  --title "[VIDEO TITLE] — Free Resource Guide" \
  --description-file ~/content/YYYY-MM-DD-SLUG/gumroad-description.txt \
  --thumbnail "https://i.ytimg.com/vi/VIDEO_ID/maxresdefault.jpg"
```

Script runs headed (visible browser) by default. Session is already saved — no login needed.

If script fails, save the HTML and note "Upload manually to YOUR_USERNAME.gumroad.com".

---

### Phase 4 — After LinkedIn Personal Post URL AND Gumroad URL Both Confirmed

**HARD GATE — do not start Step 11 until BOTH are true:**
1. `blotato_get_post_status` for the LinkedIn personal post has returned a real post URL (not `https://www.linkedin.com/feed/`)
2. The Gumroad publish script has returned a confirmed Gumroad product URL (not a placeholder)

Gumroad should be kicked off early in Phase 2 so it has time to complete. But LeadShark must never fire with a placeholder URL — it has no PATCH/PUT endpoint, so there is no way to update the DM template after creation without deleting and recreating the automation.

### Step 11 — Wire LeadShark Automation (LinkedIn Personal)

**Skip if this is a discussion video with no Gumroad guide.**

LeadShark auto-DMs anyone who comments the keyword on the personal LinkedIn post (654 only — not the Build Room page).

**1. Get the real post URL (two-step — Blotato returns a generic URL initially)**

Blotato initially returns `https://www.linkedin.com/feed/` — not the real post URL. Poll until `status` resolves, then fall back to the LeadShark stats API if needed.

**Step A — Poll Blotato until published (up to 3 minutes):**
```bash
for i in {1..12}; do
  result=$(curl -s "https://backend.blotato.com/v2/posts/POST_SUBMISSION_ID" \
    -H "blotato-api-key: $BLOTATO_API_KEY")
  status=$(echo "$result" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('status',''))")
  url=$(echo "$result" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('publicUrl') or d.get('postUrl') or d.get('url') or '')")
  if [[ "$status" == "published" || "$status" == "succeeded" || "$status" == "completed" ]]; then
    echo "URL: $url"
    break
  fi
  sleep 15
done
```

**Step B — If URL still lacks an activity ID, hit the LeadShark stats API:**

Blotato sometimes resolves to `https://www.linkedin.com/feed/` even after status = published. In that case, LeadShark has already indexed the post from your connected account — query it directly using the first line of your post as a matcher:

```bash
curl -s "https://apex.leadshark.io/api/post-stats" \
  -H "x-api-key: $LEADSHARK_API_KEY" | python3 -c "
import sys, json
hook = 'FIRST_LINE_OF_YOUR_POST'.strip().lower()
items = json.load(sys.stdin).get('items', [])
match = next((i for i in items if (i.get('text') or '').strip().lower().startswith(hook)), None)
if match:
    print('social_id:', match.get('social_id'))
    print('share_url:', match.get('share_url'))
else:
    print('not found')
"
```

The `social_id` will be `urn:li:ugcPost:7150123456789012345` — use this directly as `post_id`. The `share_url` is the real post URL.

**2. Extract the post ID**

Use whichever resolved first:
- `social_id` from LeadShark stats (preferred — already a URN, no parsing needed)
- Numeric activity ID from the URL via `activity[:\-](\d+)` → format as `urn:li:ugcPost:NUMERIC_ID`

**3. Build the DM template**

For **tutorial videos**:
```
Hey {{firstName}}!

Here's the [VIDEO TITLE] guide + the full video walkthrough:

Guide (free): [GUMROAD_URL]
Video: [YOUTUBE_URL]

[One-line value statement summarizing what they'll get — e.g. "Everything you need to set up Claude Code computer use and control your desktop from your phone."]

Enjoy! Let me know if you have any questions.
```

For **discussion videos** (no Gumroad): skip this step entirely.

**4. Create the automation**

```bash
curl -s -X POST "https://apex.leadshark.io/api/automations" \
  -H "x-api-key: $LEADSHARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "[VIDEO TITLE] — [KEYWORD]",
    "post_id": "urn:li:ugcPost:NUMERIC_ID",
    "linkedin_post_url": "POST_URL",
    "keywords": ["KEYWORD"],
    "dm_template": "DM_TEMPLATE_HERE",
    "comment_reply_template": [
      "{{fullNameMention}} just sent!",
      "{{fullNameMention}} DM'"'"'d you!",
      "{{fullNameMention}} check your inbox!",
      "{{fullNameMention}} check your DMs!",
      "{{fullNameMention}} sent!"
    ],
    "non_first_degree_reply_template": ["{{fullNameMention}} connect with me!"],
    "auto_connect": true,
    "auto_like": true,
    "enable_follow_up": true,
    "follow_up_template": "Hey {{firstName}}, in my experience people who connect with my content are either trying to build an audience or get more clients. Can I help you with either one?",
    "follow_up_delay_minutes": 4320,
    "follow_up_only_if_no_response": false
  }'
```

`follow_up_delay_minutes: 4320` = 72 hours. `follow_up_only_if_no_response: false` — fires even if they replied with "thanks", since that's not real engagement.

A `409` response means the automation already exists for this post — not an error, treat as success.

If `LEADSHARK_API_KEY` is not set in the environment, log a warning and skip. Do not block the cascade.

Save automation ID to `~/content/YYYY-MM-DD-SLUG/leadshark.md`.

---

### Step 11b — Wire ManyChat Funnel (Instagram)

Always run for both tutorial and discussion — the Instagram carousel always uses a keyword CTA.

**Context available at this point:**
- Keyword — from Step 3
- Video title — from Step 3
- YouTube URL — from Step 1
- Gumroad URL — from Step 10 (tutorial only; omit Link 2 for discussion)

**Generate copy (no approval pause — cascade is autonomous):**

**Opening DM:** One sentence, curiosity or direct value. One button, max 20 chars.
- Tutorial example: "Want the free [VIDEO TITLE] guide? Tap below 👇" → button "Send me the link"
- Discussion example: "Want the full breakdown? Tap below 👇" → button "I want it"

**Link DM:** Short delivery. No inline URLs — links go as buttons only.
- Button 1: YouTube URL → label "Watch the video" (or tighter if needed, max 20 chars)
- Button 2: Gumroad URL → label "Free guide" (tutorial only — omit for discussion)
- Body: "Here you go 👇"

**Follow-up DM:** One line, gentle. No URLs.
- Example: "Did you grab it? Link's still above 👆"

**Then invoke the `/manychat` skill** passing all generated copy and URLs directly — skip Step 1 (info gathering) and Step 2 (approval) since we already have everything. Jump straight to Step 3 (browser automation).

The `/manychat` skill will:
1. Log into ManyChat via Playwright (session should already be active)
2. Duplicate the "LEADMAGNET TEMPLATE" flow
3. Rename it: `[KEYWORD] - [Video Title short] - [MM/DD/YYYY]`
4. Fill in keyword, opening DM, link DM, follow-up DM, and button URLs
5. Save + Go Live
6. Append to `~/.claude/skills/manychat/funnel-log.md`

Save flow name + keyword to `~/content/YYYY-MM-DD-SLUG/manychat.md`.

---

### Phase 5 — After All Above Complete

### Step 12 — Summary Report

After all steps complete:

```
## Cascade Complete — [VIDEO TITLE]

**Video:** [URL]
**Type:** Tutorial / Discussion
**Saved to:** ~/content/YYYY-MM-DD-SLUG/

### Published ✓
- LinkedIn personal (654) — post ID: [X]
- LinkedIn Build Room (654 + pageId 107873537) — post ID: [X]
- Facebook Build Room page — MANUAL (page not connected in Blotato)
- Instagram carousel (571) — post ID: [X]
- TikTok carousel (560) — post ID: [X]
- X/Twitter (906) — post ID: [X] (thread: take + link reply)
- Pinterest (148) — pin ID: [X]
- Reddit (r/[SUBREDDIT]) — post URL: [X] (YouTube link in first comment)

### LeadShark ✓ (tutorial only)
- Keyword: [KEYWORD]
- Automation ID: [X]
- DM sends: Gumroad guide URL + YouTube URL
- Wired to: LinkedIn personal post (654)

### ManyChat ✓
- Keyword: [KEYWORD]
- Flow name: [X]
- DM sends: YouTube URL (+ Gumroad URL if tutorial)
- Wired to: Instagram @YOUR_YOUTUBE_CHANNEL

### Phase 2 (after editing clips)
- short-form.md contains 3-5 clip briefs
- Post to Instagram Reels (571), TikTok video (560), YouTube Shorts (323) via Blotato

### Files
- linkedin.md
- facebook.md
- twitter.md
- instagram-carousel.md
- pinterest.md
- reddit.md
- short-form.md
- leadshark.md (tutorial only)
- manychat.md
- guide.html (tutorial only)

### Pending
- Facebook (manual — Build Room page not connected in Blotato)
- Gumroad: [auto-published / upload manually]
```

---

## Autonomy Rules

**If Duncan says "just do everything"** — skip approval pauses, publish directly, save all files.

**If only one piece is needed** — still fetch the transcript, only generate that piece.

**If a Blotato post fails** — log the error, save the content to file, flag it in the summary. Never silently skip.

---

## Voice Guidelines

- Direct, practitioner-to-practitioner. Not influencer energy.
- Avoid: "game-changer", "dive deep", "navigate", "it's worth noting", "let's explore", "revolutionize"
- No em-dashes in body copy
- LinkedIn: short paragraphs (1-3 lines max, lots of whitespace), hooks that create curiosity gaps
- Specific beats vague: "I built this in 2 hours with Claude Code" > "AI can save you time"
- Build Room = Duncan's community (skool.com/buildroom) — reference naturally when relevant
- All CTAs funnel back to the YouTube video first, Build Room second

---

## Channel Info

- Handle: `@YOUR_YOUTUBE_CHANNEL`
- Channel ID: `UC37JpWP5PxLSma2lh79HU9A`
- Community: The Build Room (skool.com/buildroom)
- Gumroad: YOUR_USERNAME.gumroad.com
